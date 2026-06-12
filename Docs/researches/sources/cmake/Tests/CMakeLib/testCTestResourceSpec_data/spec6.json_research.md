# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec6.json

## Purpose
Negative fixture showing that entries inside `local` must be objects, not arrays.

## Important APIs/Data Structures
- Valid top-level schema except `local` contains `[ [] ]`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx` with expected failure.

## Dependencies
- JSON resource-spec parser.

## Integration Points
- Defines the expected element type for `local`.

## Risks
- None beyond schema evolution.

## Test/Build Signals
- Expected parse result is `false`.
