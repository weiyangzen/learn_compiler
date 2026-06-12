# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec24.json

## Purpose
Negative fixture verifying that a version object missing `major` is invalid.

## Important APIs/Data Structures
- `version` object with only `minor`.
- Empty `local`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- JSON resource-spec parser.

## Integration Points
- Complements `spec23.json` by covering the other missing field.

## Risks
- None beyond parser schema changes.

## Test/Build Signals
- Expected parse result is `false`.
