# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec12.json

## Purpose
Negative fixture proving that the top-level resource spec cannot be a JSON array.

## Important APIs/Data Structures
- Raw content is `[]`.

## Control Flow
- `testCTestResourceSpec.cxx` attempts to parse it and expects the parser to reject the top-level type.

## Dependencies
- Consumed by `cmCTestResourceSpec::ReadFromJSONFile`.

## Integration Points
- Documents that the parser expects an object-shaped schema root.

## Risks
- Minimal file, but useful for guarding against accidental permissiveness in generic JSON readers.

## Test/Build Signals
- Expected parse result is `false`.
