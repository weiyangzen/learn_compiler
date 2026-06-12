# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec25.json

## Purpose
Negative fixture showing that minor version `1` is unsupported when the parser expects `1.0`.

## Important APIs/Data Structures
- `version.major = 1`, `version.minor = 1`.

## Control Flow
- Read by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Version validation in `cmCTestResourceSpec`.

## Integration Points
- Pins compatibility to a specific schema revision rather than any `1.x`.

## Risks
- If minor-version compatibility broadens, this fixture will need updates.

## Test/Build Signals
- Expected parse result is `false`.
