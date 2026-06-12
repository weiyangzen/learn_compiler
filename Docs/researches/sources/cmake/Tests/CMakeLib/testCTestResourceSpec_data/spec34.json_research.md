# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec34.json

## Purpose
Negative fixture showing that string-typed minor version values are invalid in array form.

## Important APIs/Data Structures
- `version: [1, "0"]`.

## Control Flow
- Consumed by `testCTestResourceSpec.cxx` with expected failure.

## Dependencies
- Resource-spec parser.

## Integration Points
- Array-form counterpart to `spec28.json`.

## Risks
- Would change if array-form numeric-string coercion were supported.

## Test/Build Signals
- Expected parse result is `false`.
