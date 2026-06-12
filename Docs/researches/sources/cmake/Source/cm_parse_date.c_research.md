# Research: sources/cmake/Source/cm_parse_date.c

## Purpose
Brings libarchive’s date parser into the CMake source tree under the exported symbol `cm_parse_date`.

## Important APIs/Data Structures
- Defines `CM_PARSE_DATE` and `archive_parse_date` redirection macros before including `archive_parse_date.c`.
- The resulting exported function is `cm_parse_date(time_t now, char const* str)`.

## Control Flow
All real control flow lives in the vendored libarchive source. This wrapper file exists to rename the function and set one compile-time macro that suppresses `localtime_r` usage assumptions from the larger libarchive configuration context.

## Dependencies
- `cm_parse_date.h`.
- `../Utilities/cmlibarchive/libarchive/archive_parse_date.c`.

## Integration Points
Any CMake code needing human-readable date parsing can call `cm_parse_date` without depending directly on libarchive symbols or headers.

## Risks
Behavior is effectively outsourced to a vendored third-party implementation, so upgrades to libarchive may change parsing semantics. The wrapper’s macro-based configuration is narrow and easy to overlook when debugging platform-specific time parsing.

## Test/Build Signals
Tests should focus on the exported CMake-facing behavior: absolute dates, relative dates against `now`, invalid strings, and platform-specific timezone behavior. Build coverage should ensure the included libarchive source compiles cleanly in CMake’s configuration environment.
