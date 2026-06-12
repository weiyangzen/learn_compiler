# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec17.json

## Purpose
Negative fixture checking that a resource instance ID of `"A"` is rejected even though uppercase resource-class keys may be allowed.

## Important APIs/Data Structures
- Valid top-level schema.
- Invalid `gpus` item with uppercase string ID `"A"`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects schema failure.

## Dependencies
- Parsed through `cmCTestResourceSpec::ReadFromJSONFile`.

## Integration Points
- Distinguishes validation rules for resource-class names from resource-instance IDs.

## Risks
- If ID validation is loosened, this fixture’s expected outcome would change.

## Test/Build Signals
- Expected parse result is `false`.
