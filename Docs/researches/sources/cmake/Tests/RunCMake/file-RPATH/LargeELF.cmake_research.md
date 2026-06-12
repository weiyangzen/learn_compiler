# Research: sources/cmake/Tests/RunCMake/file-RPATH/LargeELF.cmake

## Purpose
This CMake script defines or exercises the `LargeELF` scenario in the `file-RPATH` test area. It uses commands such as `enable_language, add_executable, set_property, install` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, add_executable, set_property, install`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `add_executable, set_property, install` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `LargeELF.c`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-RPATH`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, add_executable, set_property, install`. File snapshot: enable_language(C) add_executable(LargeELF LargeELF.c) set_property(TARGET LargeELF PROPERTY INSTALL_RPATH "/test") install(TARGETS LargeELF)
