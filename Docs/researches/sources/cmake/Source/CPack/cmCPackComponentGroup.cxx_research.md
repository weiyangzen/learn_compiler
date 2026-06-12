# Research: sources/cmake/Source/CPack/cmCPackComponentGroup.cxx

## Purpose
Implements installed-size calculation helpers for `cmCPackComponent`.

## Important APIs/Data Structures
- `GetInstalledSize()` sums file lengths under a supplied install directory and caches the total in `TotalSize`.
- `GetInstalledSizeInKbytes()` rounds cached size to the nearest kilobyte with a minimum of 1 KB.

## Control Flow
The first size request populates `TotalSize` by iterating `Files` and asking `cmSystemTools::FileLength()` for each staged path. Later calls reuse the cached value.

## Dependencies
Uses component file lists from the header and `cmSystemTools` for file-length queries.

## Integration Points
Supports generators or UIs that need package/component size information, including component-based installers.

## Risks
Caching never invalidates, so calling this before the component file list stabilizes would produce stale size information. Directory sizes are ignored; only files contribute.

## Test/Build Signals
This is a small targeted test surface: repeated calls, empty component behavior, rounding, and missing-file behavior through `FileLength()`.
