# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec28.json

## Purpose
Negative fixture checking that `version.minor` must be numeric, not a string.

## Important APIs/Data Structures
- `version.major = 1`, `version.minor = "0"`.

## Control Flow
- Read by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Resource-spec parser type validation.

## Integration Points
- Complements `spec27.json` for the other version field.

## Risks
- Numeric-string coercion changes would affect this outcome.

## Test/Build Signals
- Expected parse result is `false`.
