# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec1.json

## Purpose
Positive fixture for `cmCTestResourceSpec` parsing that demonstrates the full expected schema with version information, local resource lists, explicit slot counts, and ignored reserved metadata.

## Important APIs/Data Structures
- JSON object with `version.major`, `version.minor`, and `local`.
- `local` contains a `gpus` array with resource objects and a `threads` array.
- Hidden metadata key `.reserved`.

## Control Flow
- No executable logic; `testCTestResourceSpec.cxx` reads this file and expects parsing to succeed, producing a spec with `gpus` resources `2` and `e`, plus an empty `threads` set.

## Dependencies
- Consumed by `cmCTestResourceSpec::ReadFromJSONFile`.

## Integration Points
- Documents accepted schema details: string IDs, default slot count when omitted, empty resource arrays, and ignored dot-prefixed keys.

## Risks
- If reserved-key handling changes, this fixture’s interpretation will change even though the JSON stays valid.
- Serves as the primary positive example, so schema readers may overgeneralize from it.

## Test/Build Signals
- Expected parse result is `true` in `testCTestResourceSpec.cxx`.
- Only fixture in the listed set with a non-empty expected deserialized resource map.
