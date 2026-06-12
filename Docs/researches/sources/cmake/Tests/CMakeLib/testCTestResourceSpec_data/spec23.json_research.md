# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec23.json

## Purpose
Negative fixture verifying that a version object missing `minor` is invalid.

## Important APIs/Data Structures
- `version` object with only `major`.
- Empty `local`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Consumed by the resource-spec parser.

## Integration Points
- Part of the version-field completeness matrix.

## Risks
- None beyond schema evolution.

## Test/Build Signals
- Expected parse result is `false`.
