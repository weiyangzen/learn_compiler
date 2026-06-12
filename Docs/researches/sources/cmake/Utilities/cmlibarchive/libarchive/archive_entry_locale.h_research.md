# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry_locale.h

## Purpose
This internal header declares the locale-aware `archive_entry` accessors and mutators used by format readers and writers that need explicit character-set conversion control.

## Important APIs/Data Structures
The file forward-declares `struct archive_entry` and `struct archive_string_conv`, then exposes `_archive_entry_*_l` functions for gname, hardlink, pathname, symlink, uname, ACL text conversion, and locale-aware copy operations. The `#define archive_entry_*_l _archive_entry_*_l` aliases preserve a public-looking naming style while keeping the symbols internal.

## Control Flow
There is no executable logic here, but the API contract is explicit: these helpers return `0` for successful conversion and `-1` for failure, which differs from many ordinary `archive_entry` getters/setters. The separation indicates that callers using these functions are expected to make conversion results part of their own read/write control flow.

## Dependencies
This header is internal-only via `__LIBARCHIVE_BUILD`. It depends on the existence of the multibyte-string conversion machinery represented by `archive_string_conv`, but it does not define that machinery itself.

## Integration Points
The declarations bridge `archive_entry.c` and format-specific readers/writers that need deterministic charset transcoding rather than the default implicit conversions performed by ordinary getters/setters.

## Risks
The alternate return convention is easy to misuse if a caller assumes the standard `archive_entry` API style. Because the file is declaration-only, drift between these prototypes and the actual implementations in `archive_entry.c` would be a fragile build-time failure.

## Test/Build Signals
Useful signals are successful internal compilation with `__LIBARCHIVE_BUILD` defined and runtime tests that verify explicit conversion failures are surfaced through the documented `0`/`-1` convention.
