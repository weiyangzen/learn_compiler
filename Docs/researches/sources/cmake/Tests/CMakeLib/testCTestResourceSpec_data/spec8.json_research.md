# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec8.json

## Purpose
Negative fixture showing that resource entries inside a class array must be objects, not arrays.

## Important APIs/Data Structures
- `gpus` contains `[ [] ]`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx` with expected failure.

## Dependencies
- JSON resource-spec parser.

## Integration Points
- Refines the schema for individual resource entries.

## Risks
- None beyond parser looseness changes.

## Test/Build Signals
- Expected parse result is `false`.
