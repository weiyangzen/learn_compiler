# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec35.json

## Purpose
Negative fixture checking that a string top-level version `"1"` is invalid.

## Important APIs/Data Structures
- `version` is a scalar string instead of an object.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- JSON resource-spec parser.

## Integration Points
- Guards against overly permissive version parsing.

## Risks
- None beyond schema-format changes.

## Test/Build Signals
- Expected parse result is `false`.
