# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec_data/spec2.json

## Purpose
Baseline positive fixture representing the minimal valid resource specification: supported version plus an empty `local` resource list.

## Important APIs/Data Structures
- `version` object with `major: 1`, `minor: 0`.
- Empty `local` array.

## Control Flow
- Parsed by `testCTestResourceSpec.cxx` and expected to succeed, producing an empty/default `cmCTestResourceSpec`.

## Dependencies
- Resource-spec JSON parser.

## Integration Points
- Establishes the parser’s minimal accepted input.

## Risks
- If the parser later requires at least one resource entry, this fixture would need adjustment.

## Test/Build Signals
- Expected parse result is `true`.
