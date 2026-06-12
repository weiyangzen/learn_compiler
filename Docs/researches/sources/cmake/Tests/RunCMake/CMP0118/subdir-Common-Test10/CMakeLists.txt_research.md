# Research: sources/cmake/Tests/RunCMake/CMP0118/subdir-Common-Test10/CMakeLists.txt

## Purpose
Golden text artifact used by the RunCMake harness.

## Important APIs/Data Structures
Text-only oracle with no callable API.
Policy markers visible in this file: None declared in this file.

## Control Flow
The harness compares produced text against this file. Preview: `add_custom_command( |   OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/../Generated_source4.txt" |   COMMAND ${CMAKE_COMMAND} -E copy "${CMAKE_CURRENT_SOURCE_DIR}/Source.txt.in" |                                    "${CMAKE_CURRENT_BINARY_DIR}/../Gene`.

## Dependencies
Paired with same-stem driver files.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Consumed by the local RunCMake case.

## Risks
High sensitivity to formatting drift.

## Test/Build Signals
33 lines, 1517 characters.
Listed source size: 1517 bytes.
