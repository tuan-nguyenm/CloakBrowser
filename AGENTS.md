# Agent Instructions

## Safety rules for this fork (read first)

Before you build, run or reconfigure CloakBrowser, read [SAFE-USE.md](SAFE-USE.md) and follow it. Its rules take priority over finishing a task quickly. If a task needs one broken, stop and ask the user.

In short:

1. Publish ports on `127.0.0.1` only.
2. Mount nothing from the host: no home directory, no Docker socket, no `--privileged`.
3. CDP has no authentication, so rule 1 has no exceptions.
4. Build from this fork or pin images by digest, and leave `CLOAKBROWSER_AUTO_UPDATE=false` alone once it is set.
5. No real email for the license key and no real accounts in the browser.
