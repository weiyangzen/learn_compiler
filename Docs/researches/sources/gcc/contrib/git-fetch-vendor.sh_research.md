# Research: sources/gcc/contrib/git-fetch-vendor.sh

## Purpose
This script configures a git remote that tracks GCC vendor refs under `refs/vendors/<vendor>/...`, making vendor branches visible as local remote-tracking branches.

## Important APIs/data structures
It uses git config keys under `remote.vendors/<vendor>.*`, reads `gcc-config.upstream`, and optionally installs a push refspec when `--enable-push` is requested. The `usage` helper enumerates known vendor names via `git ls-remote`.

## Control flow
The script first requires `gcc-config.upstream`, then parses either `<vendor>` or `--enable-push <vendor>`. It copies the upstream remote’s URL and optional pushurl into `remote.vendors/<vendor>`, installs fetch refspecs for vendor heads and tags, and either sets or removes a push refspec. It finishes with `git fetch vendors/<vendor>`.

## Dependencies
Depends on `git`, a configured upstream remote from `gcc-git-customization.sh`, and reachable vendor refs on that remote.

## Integration points
It is the setup step required by `git-add-vendor-branch.sh`. The configured remote integrates vendor namespaces into ordinary git branch and fetch operations.

## Risks
Enabling push broadens the chance of accidental writes into vendor namespaces, which the script warns about. The remote URL is inherited from upstream, so misconfigured upstream values propagate here.

## Test/build signals
Success is a usable `vendors/<vendor>` remote plus a successful fetch populating `refs/remotes/vendors/<vendor>/*`.
