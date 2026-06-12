# Research: sources/cmake/Tests/CMakeLib/testXMLParser.cxx

## Purpose
This file is a minimal smoke test for `cmXMLParser`. It only verifies that a parser instance can parse a known XML fixture file successfully.

## Important APIs/Data Structures
- `cmXMLParser`.
- `ParseFile` invoked with a fixture path assembled from `SOURCE_DIR`.

## Control Flow
- `testXMLParser` constructs a plain `cmXMLParser`.
- It calls `ParseFile` on `testXMLParser.xml`.
- If parsing fails it prints a generic error and returns `1`; otherwise it returns `0`.

## Dependencies
- `cmXMLParser.h`.
- `testConfig.h` for `SOURCE_DIR`.
- Standard IO for error reporting.

## Integration Points
- Confirms the parser can consume an external XML fixture from the source tree.
- The inline `TODO` indicates intended future integration through subclassing and attribute checks, but that is not implemented here.

## Risks
- Coverage is extremely shallow: it does not inspect parser callbacks, node structure, or attributes.
- A successful parse only proves the fixture is accepted, not that parsed content is interpreted correctly.

## Test/Build Signals
- Returns `1` if `ParseFile` fails, with `cmXMLParser failed!` on `stderr`.
- Returns `0` otherwise.
