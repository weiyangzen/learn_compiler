# Research: sources/cmake/Source/CMakeVersion.bash

## Purpose
Maintenance script that refreshes `CMake_VERSION_PATCH` to the current date and synchronizes the copyright year in `LICENSE.rst`.

## Important APIs/Data Structures
- `version_file="${BASH_SOURCE%/*}/CMakeVersion.cmake"`.
- Optional `-f` flag broadens the accepted patch-number pattern.
- Uses `sed -i`, `date +%Y%m%d`, and `grep -E`.
- Extracts `version_patch_year` from the `set(CMake_VERSION_PATCH ...)` line.

## Control Flow
- Accepts either no arguments or `-f`; anything else prints usage and exits `1`.
- Updates the patch component in `CMakeVersion.cmake` if it matches either an 8-digit date or, with `-f`, any numeric patch.
- Reads the updated patch line; if it still looks like an 8-digit date, extracts the year and rewrites the copyright year in `../LICENSE.rst`.

## Dependencies
- Requires a Bash environment plus `sed`, `grep`, and `date`.
- Assumes the formatting of `CMakeVersion.cmake` and `LICENSE.rst` matches the embedded regexes.

## Integration Points
- Intended for maintainers bumping development snapshots, likely as part of release/version housekeeping.

## Risks
- In-place `sed` edits are formatting-sensitive.
- The script only updates copyright if the patch matches an 8-digit date pattern after editing.
- Non-GNU `sed` behavior may vary across hosts.

## Test/Build Signals
- Usage errors return non-zero.
- Successful runs rewrite `CMakeVersion.cmake` and potentially `LICENSE.rst`; there is no additional output.
