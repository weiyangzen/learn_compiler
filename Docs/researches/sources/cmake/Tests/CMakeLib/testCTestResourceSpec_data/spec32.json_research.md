# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec32.json

## Purpose
Negative fixture checking that version array `[2, 0]` is rejected because the major version is unsupported.

## Important APIs/Data Structures
- Two-element version array form with major `2`.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Resource-spec version validator.

## Integration Points
- Mirrors `spec26.json` but with array syntax.

## Risks
- Would need revision when major version 2 becomes supported.

## Test/Build Signals
- Expected parse result is `false`.
