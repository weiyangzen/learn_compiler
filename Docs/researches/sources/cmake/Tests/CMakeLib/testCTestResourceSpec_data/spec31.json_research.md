# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec31.json

## Purpose
Negative fixture checking that version array `[1, 1]` is rejected because the minor component is unsupported.

## Important APIs/Data Structures
- Two-element version array form.

## Control Flow
- Read by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Version-format and compatibility validation.

## Integration Points
- Mirrors `spec25.json` but in array form.

## Risks
- Broader version compatibility or array-format acceptance would change this case.

## Test/Build Signals
- Expected parse result is `false`.
