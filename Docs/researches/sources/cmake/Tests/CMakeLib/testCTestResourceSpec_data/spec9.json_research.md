# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec9.json

## Purpose
Negative fixture confirming that each resource entry must include required fields such as `id`.

## Important APIs/Data Structures
- `gpus` contains an empty object.

## Control Flow
- Read by `testCTestResourceSpec.cxx`, which expects schema failure.

## Dependencies
- Resource-spec parser.

## Integration Points
- Captures minimal entry requirements for resource objects.

## Risks
- If defaults for missing IDs were ever added, this expectation would change.

## Test/Build Signals
- Expected parse result is `false`.
