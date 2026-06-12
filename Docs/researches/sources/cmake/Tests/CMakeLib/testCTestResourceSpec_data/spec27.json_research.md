# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec27.json

## Purpose
Negative fixture checking that `version.major` must be numeric, not a string.

## Important APIs/Data Structures
- `version.major = "1"`, `version.minor = 0`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx` with expected failure.

## Dependencies
- JSON type validation in the parser.

## Integration Points
- Covers typed version-field validation, not just presence.

## Risks
- Relaxed numeric-string coercion would alter this result.

## Test/Build Signals
- Expected parse result is `false`.
