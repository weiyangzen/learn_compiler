# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec21.json

## Purpose
Negative fixture checking that a two-element array `[1, 0]` is not accepted as the `version` representation in this schema.

## Important APIs/Data Structures
- `version` array instead of object.
- Empty `local` list.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Resource-spec JSON parser.

## Integration Points
- Helps pin the accepted version encoding format.

## Risks
- Parser support for alternate version forms would change this case.

## Test/Build Signals
- Expected parse result is `false`.
