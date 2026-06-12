# Research: sources/cmake/Tests/RunCMake/LanguageStandards/StdLatest-CXX.cmake

## Purpose
This CMake script encodes a focused `LanguageStandards` test case. It uses commands such as `enable_language, set, message, add_executable, target_compile_features` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, set, message, add_executable, target_compile_features`. Key variables referenced: `CMAKE_CXX_STANDARD_LATEST`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `set, message, add_executable, target_compile_features` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `StdLatest-CXX.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LanguageStandards` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, set, message, add_executable, target_compile_features`. Companion artifacts mentioned in-file: `StdLatest-CXX.c`. File snapshot: enable_language(CXX) set(CMAKE_CXX_SCAN_FOR_MODULES OFF) # In case C++20 or higher is the latest. message(STATUS "CMAKE_CXX_STANDARD_LATEST='${CMAKE_CXX_STANDARD_LATEST}'")
