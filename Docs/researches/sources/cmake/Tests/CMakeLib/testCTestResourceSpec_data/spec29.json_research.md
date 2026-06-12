# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec29.json

## Purpose
Negative fixture showing that a three-element version array `[1, 0, 0]` is not accepted.

## Important APIs/Data Structures
- `version` encoded as an array with three values.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- JSON resource-spec parser.

## Integration Points
- Extends the alternate-version-format rejection matrix.

## Risks
- None beyond parser-format evolution.

## Test/Build Signals
- Expected parse result is `false`.
