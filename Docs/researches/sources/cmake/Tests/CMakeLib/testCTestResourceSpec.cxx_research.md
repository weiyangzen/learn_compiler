# Research: sources/cmake/Tests/CMakeLib/testCTestResourceSpec.cxx

## Purpose
End-to-end parser test for JSON resource specification files consumed by CTest.

## Important APIs/Data Structures
- `ExpectedSpec` fixture with relative file path, expected parse result, and expected `cmCTestResourceSpec` value.
- Static table `expectedResourceSpecs` covering `spec1.json` through `spec36.json` and a missing file case.
- `cmCTestResourceSpec::ReadFromJSONFile`.

## Control Flow
- Requires a base source-directory argument from the test launcher.
- For each fixture, constructs a path into `testCTestResourceSpec_data`, reads the JSON file, and compares both the boolean parse result and resulting spec object to expectations.
- Returns `-1` on any mismatch.

## Dependencies
- Includes `cmCTestResourceSpec.h` and `cmJSONState.h`.
- Depends on the adjacent `testCTestResourceSpec_data/*.json` fixture files.

## Integration Points
- Central consumer of the listed JSON fixture set.
- Connects parser behavior to downstream allocator tests by ensuring valid specs deserialize into the right resource map shape.

## Risks
- The expected table encodes exact acceptance/rejection outcomes for many malformed JSON variants; parser tolerance changes will create many deliberate diffs.
- Uses command-line source-dir wiring from `Tests/CMakeLib/CMakeLists.txt`, so incorrect test arguments break all fixture resolution.

## Test/Build Signals
- Aggregated under `CMakeLibTests` with `${CMAKE_CURRENT_SOURCE_DIR}` passed as a runtime argument.
- Covers successful parses, malformed JSON, schema mismatches, version mismatches, and nonexistent files.
