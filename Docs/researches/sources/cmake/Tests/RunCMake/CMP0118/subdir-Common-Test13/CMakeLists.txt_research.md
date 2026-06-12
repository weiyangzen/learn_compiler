# Research: sources/cmake/Tests/RunCMake/CMP0118/subdir-Common-Test13/CMakeLists.txt

## Purpose
Golden text artifact used by the RunCMake harness.

## Important APIs/Data Structures
Text-only oracle with no callable API.
Policy markers visible in this file: None declared in this file.

## Control Flow
The harness compares produced text against this file. Preview: `# Note: Target "custom4" was not created in this directory, so setting this build-event will fail! | add_custom_command(TARGET custom4 PRE_BUILD |   COMMAND ${CMAKE_COMMAND} -E copy "${CMAKE_CURRENT_SOURCE_DIR}/Source.txt.in" |             `.

## Dependencies
Paired with same-stem driver files.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Consumed by the local RunCMake case.

## Risks
High sensitivity to formatting drift.

## Test/Build Signals
36 lines, 1895 characters.
Listed source size: 1895 bytes.
