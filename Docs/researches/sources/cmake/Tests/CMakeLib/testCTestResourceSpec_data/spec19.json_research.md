# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec19.json

## Purpose
Negative fixture checking that `version` cannot be a bare integer.

## Important APIs/Data Structures
- `version: 1`.
- Empty `local` array.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure due to wrong version schema shape.

## Dependencies
- Consumed by `cmCTestResourceSpec::ReadFromJSONFile`.

## Integration Points
- Part of the version-schema validation matrix.

## Risks
- None beyond parser-schema evolution.

## Test/Build Signals
- Expected parse result is `false`.
