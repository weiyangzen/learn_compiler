# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec11.json

## Purpose
Negative fixture verifying that `slots` must be numeric, not a string token.

## Important APIs/Data Structures
- Standard `version` and `local` envelope.
- `gpus[0].slots` is the invalid string `"giraffe"`.

## Control Flow
- Read by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Evaluated by the JSON resource-spec parser.

## Integration Points
- Captures slot-type validation for resource entries.

## Risks
- Any parser relaxation for numeric strings would alter the expected outcome.

## Test/Build Signals
- Expected parse result is `false`.
