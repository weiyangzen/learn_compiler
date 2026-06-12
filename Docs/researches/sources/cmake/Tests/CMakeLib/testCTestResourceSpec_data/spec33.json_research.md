# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec33.json

## Purpose
Negative fixture showing that string-typed major version values are invalid in array form.

## Important APIs/Data Structures
- `version: ["1", 0]`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- JSON type validation in the parser.

## Integration Points
- Array-form counterpart to `spec27.json`.

## Risks
- Numeric-string coercion changes would alter this expected result.

## Test/Build Signals
- Expected parse result is `false`.
