# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec20.json

## Purpose
Another positive minimal fixture using the object-shaped version schema and an empty local list.

## Important APIs/Data Structures
- Same visible structure as `spec2.json`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects success.

## Dependencies
- Consumed by the resource-spec parser.

## Integration Points
- Its inclusion in the fixture matrix indicates there may be historical coverage reasons for duplicate-looking success cases in the parser suite.

## Risks
- Duplication can obscure why this case exists unless read alongside parser history.

## Test/Build Signals
- Expected parse result is `true`.
