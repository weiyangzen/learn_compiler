# Research: sources/cmake/Source/cmDocumentationEntry.h

## Purpose
Defines the atomic documentation entry structure used by `cmDocumentationSection` and the formatter.

## Important APIs/Data Structures
- `cmDocumentationEntry` fields: `Name`, `Brief`, and `CustomNamePrefix`.
- C++11 compatibility constructor for name/brief initialization.

## Control Flow
The type is passive data. Formatters interpret `Name` as the left column and `Brief` as the wrapped body; empty names indicate free-form paragraph entries.

## Dependencies
Uses only `std::string` and `cmConfigure.h`.

## Integration Points
Entries are aggregated into sections and then formatted by `cmDocumentationFormatter`. `CustomNamePrefix` lets callers influence the left-column prefix used when rendering option tables or generator lists.

## Risks
Semantics are convention-based rather than enforced, so malformed name/body combinations are possible. The compatibility constructor exists only for older language modes and must stay aligned with aggregate initialization expectations.

## Test/Build Signals
This header is simple; useful tests are indirect via section formatting and rendering of entries with empty names or custom prefixes.
