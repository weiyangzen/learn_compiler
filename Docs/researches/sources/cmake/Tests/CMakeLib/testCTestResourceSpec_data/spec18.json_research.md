# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec18.json

## Purpose
Negative fixture showing that a resource instance ID of `"-"` is rejected.

## Important APIs/Data Structures
- Standard schema envelope.
- Invalid `gpus` entry with `id: "-"`.

## Control Flow
- Consumed by `testCTestResourceSpec.cxx`, which expects parse failure.

## Dependencies
- JSON resource-spec parser.

## Integration Points
- Further narrows allowed character rules for instance IDs compared with collection keys.

## Risks
- Behavior depends on parser validation policy for IDs.

## Test/Build Signals
- Expected parse result is `false`.
