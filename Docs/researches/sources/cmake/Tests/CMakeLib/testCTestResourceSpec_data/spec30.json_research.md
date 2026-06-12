# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec30.json

## Purpose
Negative fixture showing that a one-element version array `[1]` is not valid.

## Important APIs/Data Structures
- `version` array with insufficient length.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx` and expected to fail.

## Dependencies
- Resource-spec parser.

## Integration Points
- Covers truncated alternate-version encoding.

## Risks
- None beyond version-format changes.

## Test/Build Signals
- Expected parse result is `false`.
