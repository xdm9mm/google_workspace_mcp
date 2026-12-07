# This fork — Eddington agent context

This is the account owner's personal fork of [taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp),
deployed to give AI agents access to a personal Google account (Gmail, Drive,
Calendar) as part of the "Eddington" home-lab project. `upstream` is the original
project; `origin` (this fork) is where the Eddington-specific work happens.

This file is new — everything else in the repo is upstream's, including `README.md`,
which is left alone so `git fetch upstream && git merge upstream/main` stays conflict-free.

## Status: LIVE as of 2026-10-06

**Decided: self-host it.** Built on `hLaptop-L2`, pushed to the private registry, pulled
and running on `hServer-L1` (`/srv/shared/google-workspace-mcp` — real LAN address in
the private eddington-shared repo's `mcp/servers.md`, not here), verified against the
real account: Gmail search, and a real Calendar `list_calendars` call returning live
data (including an imported external calendar) both confirmed. Registered with Claude
Code at user scope on `hLaptop-L2`.

## Read this first

The full decision record lives in the sibling repo `eddington-shared` (private, checked
out alongside this one — `../eddington-shared` if you're on the same machine as Mark's
other Eddington work):

- `notes/2026-09-23-outlook-agent-access.md`, "Related: same idea for Google" section —
  why this candidate surfaced, the concerns list, and the hosted-vs-self-host trade-off
  that got resolved 2026-10-06. (Yes, it's filed under the Outlook note — the Google idea
  was added there, not split out, since it was still an open question when written.)
- `TODO.md` — "MCP & agents" section, Done list.
- `mcp/servers.md#google-workspace-mcp-gmail--drive--calendar` — connection details,
  same hosting/transport pattern as `ha-mcp`/`unifi-network-mcp`/`synology-mcp`/
  `ap-imap-mcp`/`outlook-mcp`.
- `README.md`'s "Local vs External" section — this server is **Local** (runs on
  `hServer-L1`) even though Gmail/Drive/Calendar are **External**.

## Hard rule: keep this fork generic

Nothing committed here should include real LAN IPs, the account owner's personal
account identifiers (email address, etc.), or any secret/token. That detail belongs in
`eddington-shared` (private) or in local, gitignored `.env` files (see `.env.example`),
referenced by name only. This fork is public on GitHub (forks of a public repo can't be
made private), so treat everything committed here as world-readable.

**No agent working in this repo should ever generate, request, hardcode, or otherwise
handle the account owner's real Google password, OAuth client ID/secret, or stored
refresh token.** Those live only in the password manager, local gitignored `.env`
files, and the `store_creds` Docker volume on the deploy host — never in a file
committed here.

## What's already built here (this fork's own additions, not upstream's)

Unlike the Outlook/AP forks, **no Dockerfile or entrypoint changes were needed** —
upstream already ships a working `Dockerfile` with native streamable-HTTP support, and
its own `docker-compose.yml`/`client_secret.json` pattern was swapped for pure env vars
(`GOOGLE_OAUTH_CLIENT_ID`/`_CLIENT_SECRET`/`_REDIRECT_URI`, consumed by
`auth/google_auth.py`'s `load_client_secrets_from_env()`) — no file to mount or keep in
sync.

- `docker-compose.yaml` / `docker-compose.override.yaml` — same base-declares-`image:`,
  override-adds-`build:` split used by `ap-imap-mcp`/`outlook-mcp`, so hServer-L1 only
  ever pulls the registry image, never builds from source. `docker-compose.yaml` mounts
  `/app/store_creds` as a named volume for the encrypted-at-rest-on-disk token store.
- Upstream's `docker-compose.yml` is deleted in this fork: Compose prefers it over
  `docker-compose.yaml`, so a plain `docker compose` ran upstream's example instead of
  ours. If an upstream merge reports a modify/delete conflict on it, keep it deleted.
- `.env.example` — documents every env var this deployment actually uses; see its
  comments for the exact reasoning behind each choice. The short version:
  - `WORKSPACE_MCP_PERMISSIONS=gmail:send drive:readonly calendar:full` — Gmail capped
    at the `send` tier (includes `gmail.modify` for trashing/labels, never the
    `mail.google.com` full-access scope, so permanent delete isn't possible regardless
    of what an agent is asked to do — matches the Outlook/AP "no permanent delete"
    pattern). Drive is `readonly` (no concrete write use case was ever decided). Calendar
    is `full` (the vision note's "calendar interface" idea needs real read/write
    scheduling; calendar has no readonly-with-write middle tier, and calendar data is
    lower-stakes/more recoverable than email or files). **Do not also set
    `WORKSPACE_MCP_TOOLS`** — `main.py` treats `--tools`/`WORKSPACE_MCP_TOOLS` and
    `--permissions`/`WORKSPACE_MCP_PERMISSIONS` as mutually exclusive and hard-exits if
    both are set.
  - `WORKSPACE_MCP_HOST=0.0.0.0` — legacy streamable-HTTP (no `MCP_ENABLE_OAUTH21`) has
    no per-request MCP-level auth, so `main.py`'s `resolve_bind_host_for_transport()`
    defaults to `127.0.0.1` unless told otherwise. Set explicitly to the same
    LAN-is-the-perimeter trust model already used by every other server in this project.
  - `GOOGLE_MCP_CREDENTIALS_DIR=/app/store_creds` — **required**, not cosmetic. Without
    it, upstream's credential store defaults to `~/.google_workspace_mcp/credentials`
    (the container user's home), which isn't inside `docker-compose.yaml`'s mounted
    volume — tokens would silently vanish on every container recreation. Found by
    inspecting `docker exec`'d container filesystem after the first real OAuth grant
    landed somewhere unexpected; see the shared note's Deployment section.

## The actual auth flow (why this was harder than Outlook/AP)

Google rejects OAuth redirect URIs on any host that isn't `localhost`/a loopback address
or a public-TLD domain — confirmed hands-on in Cloud Console (a bare LAN IP redirect was
flatly refused: "must end with a public top-level domain"). So unlike
Outlook's device-code flow or IMAP's password-only auth, there's no way for
`hServer-L1` to run its own first-time (or weekly re-auth) consent directly. The actual
flow, confirmed working 2026-10-06:

1. Run this image **locally** (`hLaptop-L2` or any machine with a browser), with
   `WORKSPACE_MCP_BASE_URI=http://localhost`, `WORKSPACE_MCP_PORT=8000`,
   `GOOGLE_OAUTH_REDIRECT_URI=http://localhost:8000/oauth2callback` (this exact URI is
   registered on the OAuth client — see Cloud Console config below).
2. Call the `start_google_auth` MCP tool (`service_name`, `user_google_email`) to get
   the authorization URL; open it in a browser, sign in as the account owner, click
   through the expected "Google hasn't verified this app" warning (Testing-mode apps
   always show this, regardless of how careful the setup was), and approve the scopes.
3. The local container's own `/oauth2callback` (same FastAPI app as the MCP transport
   in streamable-http mode — confirmed in `auth/oauth_callback_server.py`) receives the
   code and stores credentials to `GOOGLE_MCP_CREDENTIALS_DIR`.
4. `docker cp` the resulting `<email>.json` out of the local container and into
   `hServer-L1`'s `google-workspace-mcp-data` volume (`docker cp` the file into
   `/app/store_creds/` inside the running production container, then `docker exec -u
   root ... chown app:app` it — the file arrives owned by the copying user, not the
   container's `app` user), then restart the production container so it picks up the
   new token from disk.

**Since 2026-11-06 this should only be needed rarely** (password change, revoked access,
6 months unused) — see "7-day refresh-token expiry" below.

**Variant used 2026-11-06 (no local Docker needed):** run the temporary container on
`hServer-L1` itself and tunnel the callback. Port 8000 is taken on the server, so publish
the temp container on `127.0.0.1:18000`:

```
docker run -d --name gwmcp-reauth --env-file .env \
  -e WORKSPACE_MCP_BASE_URI=http://localhost -e WORKSPACE_MCP_PORT=8000 \
  -e GOOGLE_OAUTH_REDIRECT_URI=http://localhost:8000/oauth2callback \
  -v gwmcp-reauth-creds:/app/store_creds -p 127.0.0.1:18000:8000 \
  vault.eddington.place:5443/google-workspace-mcp:latest
```

then `ssh -N -L 127.0.0.1:8000:127.0.0.1:18000 hserver-l1` from the machine with the
browser, call `start_google_auth` against `http://localhost:8000/mcp` (not the production
server — its redirect URI is the LAN IP, which Google rejects), approve consent, copy the
resulting `mahodson@gmail.com.json` from `gwmcp-reauth` into the production container as
in step 4, then `docker rm -f gwmcp-reauth && docker volume rm gwmcp-reauth-creds`. The
client secret never leaves the server this way.

## 7-day refresh-token expiry (fixed 2026-11-06 by publishing unverified)

**Superseded 2026-11-06:** the consent screen is now **In production, unverified**. That
was the missing option below: publishing does *not* require verification — Restricted
scopes only make Google show the "Google hasn't verified this app" warning at consent and
cap the app at 100 users lifetime, both irrelevant for a single-user tool. The 7-day
refresh-token lifetime applies only to External apps in **Testing**. Publishing first
required a homepage and privacy-policy URL on the Branding page
(`https://eddington.place`, `https://eddington.place/privacy.html`, authorized domain
`eddington.place`). The re-auth that followed (2026-11-07 01:37 UTC) is the first token
issued in production status; if it still works after 2026-11-14, the fix is confirmed.
Do **not** upload an app logo — that would trigger a verification requirement.

Original decision record, kept for context:

**Decided 2026-10-06: accept it, don't try to dodge it.** Gmail read scopes
(`gmail.readonly`, bundled into the `send` tier) and Drive read (`drive.readonly`) are
both Google **Restricted** scopes (confirmed directly in Cloud Console's Data Access
page, not just from memory of Google's docs) — moving the OAuth consent screen from
Testing to Production with Restricted scopes requires Google's formal
verification/CASA security assessment, which is weeks of process built for apps with
real external users, not a personal single-user tool. There is no config flag or
narrower-but-still-useful scope selection that avoids this for an agent that needs to
actually read Gmail. (`gmail.send`, `drive.file`, and Calendar scopes are only
"Sensitive," not Restricted, and could go to Production unverified — but the point of
this server is Gmail/Drive *read* access, so staying Restricted is unavoidable if it's
going to do anything useful.)

Practical effect: the refresh token obtained above stops working after ~7 days (Testing
mode's OAuth user cap / token lifetime policy), at which point every tool call will fail
auth and the local-auth-then-copy-to-server dance above has to be repeated. No
auto-renewal exists. If this becomes too much friction in practice, the real fix is
Google's verification process, not a workaround — revisit then.

## Google Cloud project

- **Project:** `eddington-google-mcp` (ID `celtic-current-510901-r1`) — dedicated
  project, separate from `eddington-apps` (which has its own OAuth client for the
  `myhome` app's calendar feature). Least-privilege separation, matching this project's
  dedicated-account pattern elsewhere (`agent`/`mcp-service` DSM accounts).
- **APIs enabled:** Gmail, Google Drive, Google Calendar (not Docs/Sheets/Slides/Forms/
  Chat/Tasks/Contacts/AppScript/Custom Search — this fork supports those too, but they
  were never part of the scoped decision).
- **OAuth consent screen:** External, **In production (unverified)** since 2026-11-06 —
  see "7-day refresh-token expiry" above. Branding: homepage `https://eddington.place`,
  privacy policy `https://eddington.place/privacy.html` (source:
  `eddington-public/root/privacy.html`), authorized domain `eddington.place`, no logo.
- **OAuth client:** `Eddington Google Workspace MCP`, type Web application. A LAN-IP
  redirect URI was attempted and rejected by Google (see "The actual auth flow" above);
  only the `localhost` one actually works as a live redirect target.
- **Data Access scopes registered:** `gmail.readonly`, `gmail.labels`, `gmail.modify`,
  `gmail.compose`, `gmail.send`, `drive.readonly`, `calendar`, `calendar.events` (the
  full set implied by `gmail:send`/`drive:readonly`/`calendar:full`).

## Still open

- **Confirm the production-status token survives past 2026-11-14** (see above). If it
  does, delete the pre-switch token backup at `~/.gwmcp-backup/` on `hServer-L1`.
- **Always pass `user_google_email=mahodson@gmail.com`** — calls with any other address
  (e.g. the hotmail Outlook address) fail with "No credentials found", which looks like
  an expired token but isn't.
- Only registered with Claude Code on `hLaptop-L2` so far, not Mark-PC or other
  machines.
- No draft-then-send gate on `send_gmail_message` (sends immediately) — same accepted
  gap as the Outlook/AP servers.
