# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec36.json

## Purpose
Negative fixture proving that `local` alone is insufficient; the `version` field is required.

## Important APIs/Data Structures
- JSON object with only `local`.

## Control Flow
- `testCTestResourceSpec.cxx` reads this file and expects schema rejection.

## Dependencies
- Resource-spec parser.

## Integration Points
- Complements the version-schema matrix by covering outright omission.

## Risks
- None beyond changes to required fields.

## Test/Build Signals
- Expected parse result is `false`.
