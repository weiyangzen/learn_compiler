# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_none.c

## Purpose
This file provides the no-compression write path. It preserves API compatibility for callers that want to explicitly request "no compression" without adding any filter behavior.

## Important APIs/Data Structures
- `archive_write_set_compression_none(struct archive *)`
- `archive_write_add_filter_none(struct archive *)`
- No private state or helper structures are defined in this file.

## Control Flow
Both exported functions ignore their archive argument and return `ARCHIVE_OK` immediately. No filter object is allocated, no callbacks are installed, and no downstream behavior changes.

## Dependencies
- Includes only `archive_platform.h` and `archive.h`.
- Depends on libarchive's status-code conventions, but not on the filter infrastructure used by real compressors.

## Integration Points
- Serves as the explicit "do nothing" branch for older compression-setting APIs and current add-filter APIs.
- Allows higher-level code to normalize around a filter-selection API even when no actual transform is needed.

## Risks
- There is no runtime work here, so functional risk is minimal.
- Because no filter is installed, callers expecting a concrete filter object for inspection or chaining would not get one from this path.
- The legacy `archive_write_set_compression_none()` name reflects older API shape; code reading needs to distinguish it from real filter installation.

## Test/Build Signals
- Build signal: this file has no optional feature gates and should compile on every target.
- Runtime signal: both functions always succeed, so any test failures around "no compression" likely come from surrounding archive-format logic rather than this file.
- Maintenance signal: the absence of state, allocation, and callbacks makes this a stable baseline for API smoke tests.
