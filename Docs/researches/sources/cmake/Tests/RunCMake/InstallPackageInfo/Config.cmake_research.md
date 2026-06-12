# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/Config.cmake

## Purpose
This CMake script encodes a focused `InstallPackageInfo` test case. It uses commands such as `project, get_property, if, set, else` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `project, get_property, if, set, else, endif, add_library, install`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `project` and continues through `get_property, if, set, else, endif` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `foo.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `project, get_property, if, set, else, endif`. Companion artifacts mentioned in-file: `foo.c`. File snapshot: project(Config CXX) get_property(_isMultiConfig GLOBAL PROPERTY GENERATOR_IS_MULTI_CONFIG) if(_isMultiConfig)
