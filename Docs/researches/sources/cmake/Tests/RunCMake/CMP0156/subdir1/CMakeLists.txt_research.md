# Research: sources/cmake/Tests/RunCMake/CMP0156/subdir1/CMakeLists.txt

## Purpose
Golden text artifact used by the RunCMake harness.

## Important APIs/Data Structures
Text-only oracle with no callable API.
Policy markers visible in this file: None declared in this file.

## Control Flow
The harness compares produced text against this file. Preview: `find_package_lib1() | add_library(lib2 STATIC ../lib2.c) | target_link_libraries(lib2 PUBLIC lib1::lib1)`.

## Dependencies
Paired with same-stem driver files.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Consumed by the local RunCMake case.

## Risks
High sensitivity to formatting drift.

## Test/Build Signals
5 lines, 103 characters.
Listed source size: 103 bytes.
