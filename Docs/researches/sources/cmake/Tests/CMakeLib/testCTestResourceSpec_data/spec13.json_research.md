# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec13.json

## Purpose
Malformed-input fixture verifying that syntactically invalid JSON is rejected.

## Important APIs/Data Structures
- Raw content is the non-JSON token sequence `not json`.

## Control Flow
- Read by `testCTestResourceSpec.cxx`, which expects parse failure before schema validation.

## Dependencies
- Depends on the parser’s JSON decoding stage.

## Integration Points
- Separates syntax errors from schema errors in the resource-spec fixture suite.

## Risks
- None beyond ensuring the parser still reports malformed files as failures.

## Test/Build Signals
- Expected parse result is `false`.
