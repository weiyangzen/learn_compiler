# Research: sources/gcc/contrib/git-add-vendor-branch.sh

## Purpose
This script creates a new branch in GCC’s vendor namespace, publishes it to the configured vendor remote, and sets the local branch to track the vendor ref.

## Important APIs/data structures
It parses `<vendor>/<branch>` into separate `vendor` and `branch` values using `sed`, checks `remote.vendors/<vendor>.url` in git config, and pushes to `refs/vendors/<vendor>/heads/<branch>`.

## Control flow
After validating the two required arguments, the script splits the first argument into vendor and branch components and rejects malformed names. It then verifies that vendor remote configuration exists, creates a local branch `<vendor>/<branch>` from the specified start point with `--no-track`, pushes that branch into the vendor namespace on `vendors/<vendor>`, fetches the vendor remote, and sets upstream tracking to `remotes/vendors/<vendor>/<branch>`.

## Dependencies
Depends on `git`, `sed`, and a preexisting `vendors/<vendor>` remote configured by `git-fetch-vendor.sh`.

## Integration points
It is the branch-creation complement to `git-fetch-vendor.sh`. The resulting tracked branch integrates with vendor-specific contribution or import workflows.

## Risks
The script assumes the vendor remote is writable and that the vendor namespace policy is correct. It offers only light argument validation and will terminate on any failing git command because of `-e`.

## Test/build signals
Success is a created local branch, successful remote push/fetch, and an upstream configured to `remotes/vendors/<vendor>/<branch>`.
