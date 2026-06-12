# Research: sources/cmake/Source/cm_parse_date.h

## Purpose
Declares the C-callable date parsing function exposed by CMake.

## Important APIs/Data Structures
- `time_t cm_parse_date(time_t now, char const* str);`
- `extern "C"` guards make the function usable from both C and C++.

## Control Flow
The header defines a simple functional interface: parse `str` relative to `now` and return a `time_t`. All parsing behavior lives in the implementation and vendored libarchive source.

## Dependencies
- `<time.h>`.

## Integration Points
This header provides a stable wrapper around the vendored date parser for any CMake code that wants natural-language or relative-time parsing.

## Risks
The return contract does not describe how parse failures are signaled, so callers must know the implementation semantics from elsewhere.

## Test/Build Signals
Build coverage is simple; runtime tests should cover expected success/failure conventions and relative-time interpretation.
