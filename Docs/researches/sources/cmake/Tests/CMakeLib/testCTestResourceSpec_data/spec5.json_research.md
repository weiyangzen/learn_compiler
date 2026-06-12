# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec5.json

## Purpose
Negative fixture verifying that a spec with `version` but no `local` field is invalid.

## Important APIs/Data Structures
- Version object only.

## Control Flow
- Read by `testCTestResourceSpec.cxx`, which expects failure.

## Dependencies
- Resource-spec parser required-field validation.

## Integration Points
- Complements `spec36.json` by omitting `local` instead of `version`.

## Risks
- None beyond required-field policy changes.

## Test/Build Signals
- Expected parse result is `false`.
