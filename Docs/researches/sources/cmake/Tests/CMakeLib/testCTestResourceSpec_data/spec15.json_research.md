# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec15.json

## Purpose
Positive fixture confirming that a hyphen resource-type key `"-"` is accepted.

## Important APIs/Data Structures
- Valid version object and `local` array.
- One resource class named `"-"` with no entries.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx` and expected to succeed.

## Dependencies
- Resource-spec JSON parser.

## Integration Points
- Documents permissive resource-class naming beyond alphanumeric names.

## Risks
- Future naming restrictions could invalidate this fixture.

## Test/Build Signals
- Expected parse result is `true`.
