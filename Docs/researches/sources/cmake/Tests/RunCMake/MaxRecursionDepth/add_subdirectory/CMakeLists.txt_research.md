# Research: sources/cmake/Tests/RunCMake/MaxRecursionDepth/add_subdirectory/CMakeLists.txt

## Purpose
This top-level test list configures the `add_subdirectory` RunCMake fixture. It establishes the minimum CMake context and exposes the directory to the harness.

## Important APIs/Data Structures
Primary CMake commands: `message, math, add_subdirectory`. Key variables referenced: `x`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `message` and continues through `math, add_subdirectory` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `add_subdirectory` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `message, math, add_subdirectory`. File snapshot: message("${x}") math(EXPR x "${x} + 1") add_subdirectory(. dir)
