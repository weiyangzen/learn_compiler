# Research: sources/cargo/ci/clean-test-output.sh

## Purpose
This script frees disk space during CI by deleting temporary test and benchmark output under `target/tmp` and printing disk usage before and after cleanup.

## Important APIs/Data Structures
- Shell safety options: `set -euo pipefail`.
- Uses `df -h` and `rm -rf target/tmp`.

## Control Flow
- Prints current disk usage.
- Recursively removes `target/tmp`.
- Prints disk usage again so CI logs show the effect.

## Dependencies
- Depends on running from a repository root or working directory where `target/tmp` is the intended cleanup target.
- Used by GitHub-hosted runners with standard Unix utilities.

## Integration Points
- Called multiple times by the main test workflow after test-heavy phases that generate large amounts of transient data.

## Risks
- Hardcoded path removal is safe relative to repo root but would be dangerous if run from an unintended directory.
- Only clears `target/tmp`; other disk-heavy outputs remain untouched.

## Test/Build Signals
- Not a build script itself, but it supports CI reliability by preventing out-of-disk failures.
- The two `df -h` outputs are its operational signal.
