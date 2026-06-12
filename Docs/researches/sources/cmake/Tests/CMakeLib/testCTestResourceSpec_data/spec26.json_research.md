# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec26.json

## Purpose
Negative fixture verifying that major version `2` is unsupported.

## Important APIs/Data Structures
- `version` object with `major: 2`, `minor: 0`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Resource-spec version validator.

## Integration Points
- Guards against silently accepting a future schema major version.

## Risks
- Will need revision when schema v2 support is introduced.

## Test/Build Signals
- Expected parse result is `false`.
