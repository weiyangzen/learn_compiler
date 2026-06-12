# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_by_name.c

## Purpose
This file implements string-name-based filter selection for archive writers. It lets callers request filters such as `"gzip"` or `"b64encode"` without needing numeric filter constants.

## Important APIs/Data Structures
- Static dispatch table `names[]` maps textual filter names to constructor functions.
- `archive_write_add_filter_by_name(struct archive *a, const char *name)` is the exported lookup routine.

## Control Flow
The function linearly scans `names[]`, comparing the requested name with `strcmp`. On a match it invokes the paired setter and returns that result. If no name matches, it records an `EINVAL` error that includes the unknown name, sets `a->state = ARCHIVE_STATE_FATAL`, and returns `ARCHIVE_FATAL`.

## Dependencies
- Includes `archive.h`, `archive_private.h`, and standard string support.
- Requires the referenced per-filter constructor symbols to be linked in.
- Uses `archive_set_error` and archive state constants from private headers.

## Integration Points
- Complements numeric dispatch in `archive_write_add_filter.c`.
- Serves user-facing APIs or option parsers that receive filter names from CLI/configuration layers.
- Delegates all real filter setup to the named filter implementation.

## Risks
- The dispatch table is case-sensitive and exact-match only, so user input normalization must happen before this layer if desired.
- Unknown names immediately poison the archive state as fatal, preventing continued setup/retry on the same object.
- Manual table maintenance is required whenever a filter is added, renamed, or removed.

## Test/Build Signals
- Straightforward lookup logic means tests should focus on supported names, unsupported-name fatal behavior, and consistency with the numeric dispatch table.
- Unlike the numeric variant, the LZOP entry points to `archive_write_add_filter_lzop`, so cross-check tests between both dispatch files are useful.
- Link-time failures will expose stale table entries quickly.
