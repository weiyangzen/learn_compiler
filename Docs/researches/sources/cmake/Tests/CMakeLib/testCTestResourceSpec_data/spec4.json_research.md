# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec4.json

## Purpose
Negative fixture checking that `local` must be an array, not an object.

## Important APIs/Data Structures
- Valid version object.
- Invalid `local: {}`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- JSON type validation in the parser.

## Integration Points
- Pins the container type for top-level resource groups.

## Risks
- None beyond schema changes.

## Test/Build Signals
- Expected parse result is `false`.
