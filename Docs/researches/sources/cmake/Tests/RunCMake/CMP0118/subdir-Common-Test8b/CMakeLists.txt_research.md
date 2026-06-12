# Research: sources/cmake/Tests/RunCMake/CMP0118/subdir-Common-Test8b/CMakeLists.txt

## Purpose
Golden text artifact used by the RunCMake harness.

## Important APIs/Data Structures
Text-only oracle with no callable API.
Policy markers visible in this file: None declared in this file.

## Control Flow
The harness compares produced text against this file. Preview: `# Note: Currently, `file(GENERATE)` does not set the `GENERATED` property! | file(GENERATE |   OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/../Generated_source4.txt" |   CONTENT "int func();\nint main(){ return func(); }"`.

## Dependencies
Paired with same-stem driver files.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Consumed by the local RunCMake case.

## Risks
High sensitivity to formatting drift.

## Test/Build Signals
13 lines, 477 characters.
Listed source size: 477 bytes.
