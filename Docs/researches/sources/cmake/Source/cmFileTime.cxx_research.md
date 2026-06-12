# Research: sources/cmake/Source/cmFileTime.cxx

## Purpose
This file implements the platform-specific loading of file modification times into `cmFileTime`, which is otherwise a comparison-oriented value type.

## Important APIs/Data Structures
- `Load(std::string const& fileName)` is the only implementation method.
- On POSIX, it uses `stat` and prefers nanosecond-resolution fields when available (`st_mtim` or `st_mtimespec`).
- On Windows, it uses `GetFileAttributesExW` and packs `FILETIME` high/low words into the internal `TimeType`.

## Control Flow
The function is entirely platform-branched. It first queries the filesystem, then normalizes the resulting timestamp into `Time` in units of `UtPerS`, and returns `false` on any lookup failure. POSIX falls back to second resolution if higher-resolution stat members are unavailable.

## Dependencies
Dependencies are `cm_sys_stat.h` on POSIX, Win32 file-attribute APIs on Windows, and `cmsys::Encoding::ToWide` for Unicode path conversion there.

## Integration Points
`cmFileTimeCache` relies on this implementation for actual filesystem access, while the many comparison helpers live in the header and operate over the loaded `Time` value.

## Risks
Resolution differs by platform and by available stat members, which directly affects compare-versus-compare-second semantics. The Windows path uses file attributes rather than opening the file, which is efficient but gives a different API surface than POSIX.

## Test/Build Signals
Tests should verify loading existing and missing files, sub-second comparison behavior where supported, and cross-platform consistency of second-resolution comparisons. Build sensitivity is high because the code is explicitly selected by platform macros.
