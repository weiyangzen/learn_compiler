# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec3.json

## Purpose
Negative fixture checking that the `local` array cannot contain multiple empty objects in a way the parser treats as invalid.

## Important APIs/Data Structures
- Valid version object.
- `local` array with two empty resource-group objects.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Consumed by `cmCTestResourceSpec::ReadFromJSONFile`.

## Integration Points
- Helps define structural constraints on the `local` array beyond simple type correctness.

## Risks
- Without parser internals, the exact reason for rejection is inferred from the fixture and expected result rather than explicit code in this file.

## Test/Build Signals
- Expected parse result is `false`.
