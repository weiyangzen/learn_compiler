# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec10.json

## Purpose
Negative fixture showing that a resource entry with a non-string `id` is rejected.

## Important APIs/Data Structures
- Valid top-level `version` object and `local` array.
- Invalid `gpus` entry where `id` is numeric (`4`) instead of a string.

## Control Flow
- Parsed only by `testCTestResourceSpec.cxx`, which expects this file to fail schema validation.

## Dependencies
- Consumed through `cmCTestResourceSpec::ReadFromJSONFile`.

## Integration Points
- Clarifies that resource IDs are typed, not merely printable.

## Risks
- If parser coercion were introduced, this fixture would flip from negative to positive and require updated expectations.

## Test/Build Signals
- Expected parse result is `false`.
