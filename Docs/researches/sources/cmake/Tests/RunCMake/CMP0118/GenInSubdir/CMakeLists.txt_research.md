# Research: sources/cmake/Tests/RunCMake/CMP0118/GenInSubdir/CMakeLists.txt

## Purpose
Golden text artifact used by the RunCMake harness.

## Important APIs/Data Structures
Text-only oracle with no callable API.
Policy markers visible in this file: None declared in this file.

## Control Flow
The harness compares produced text against this file. Preview: `add_custom_command( |   OUTPUT sub.txt |   COMMAND ${CMAKE_COMMAND} -E touch sub.txt |   VERBATIM`.

## Dependencies
Paired with same-stem driver files.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Consumed by the local RunCMake case.

## Risks
High sensitivity to formatting drift.

## Test/Build Signals
9 lines, 226 characters.
Listed source size: 226 bytes.
