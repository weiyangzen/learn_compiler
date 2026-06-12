# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec14.json

## Purpose
Positive fixture showing that a numeric-looking resource-type key `"0"` is accepted when mapped to an empty resource list.

## Important APIs/Data Structures
- Standard version envelope.
- `local` contains one object with key `"0"` and an empty array value.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects success and an effectively empty spec payload.

## Dependencies
- Consumed by `cmCTestResourceSpec::ReadFromJSONFile`.

## Integration Points
- Helps define allowable resource-type naming rules at the collection-key level.

## Risks
- If resource-type name validation becomes stricter, this positive fixture will need revision.

## Test/Build Signals
- Expected parse result is `true`.
