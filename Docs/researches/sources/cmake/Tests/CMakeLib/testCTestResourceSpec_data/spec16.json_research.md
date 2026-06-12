# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec16.json

## Purpose
Positive fixture confirming that uppercase resource-type keys are accepted.

## Important APIs/Data Structures
- Valid schema with a local resource class `"A"` and an empty list.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects success.

## Dependencies
- Consumed by the JSON resource-spec parser.

## Integration Points
- Together with `spec14` and `spec15`, defines accepted resource-class key character sets.

## Risks
- Naming-rule changes would alter this outcome.

## Test/Build Signals
- Expected parse result is `true`.
