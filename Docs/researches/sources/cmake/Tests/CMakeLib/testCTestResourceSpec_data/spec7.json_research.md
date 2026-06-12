# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec7.json

## Purpose
Negative fixture proving that a resource-class entry value must be an array, not an object.

## Important APIs/Data Structures
- `local[0].gpus` is `{}` instead of `[]`.

## Control Flow
- Consumed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Resource-spec parser type validation.

## Integration Points
- Guards the collection shape for each resource class.

## Risks
- None beyond parser-schema changes.

## Test/Build Signals
- Expected parse result is `false`.
