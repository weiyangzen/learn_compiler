# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec22.json

## Purpose
Negative fixture showing that an unsupported numeric `version` value `2` is rejected.

## Important APIs/Data Structures
- `version: 2`.
- Empty `local`.

## Control Flow
- Read by `testCTestResourceSpec.cxx` and expected to fail.

## Dependencies
- JSON parser plus schema/version validator.

## Integration Points
- Guards against accidental acceptance of unsupported version forms.

## Risks
- Future schema upgrades would require revisiting this outcome.

## Test/Build Signals
- Expected parse result is `false`.
