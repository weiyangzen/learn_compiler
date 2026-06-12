# Research: sources/cmake/Tests/RunCMake/LanguageStandards/StdLatest-OBJCXX.cmake

## Purpose
This CMake script encodes a focused `LanguageStandards` test case. It uses commands such as `enable_language, message, add_executable, set_property` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, message, add_executable, set_property`. Key variables referenced: `CMAKE_OBJCXX_STANDARD_LATEST`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `message, add_executable, set_property` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `StdLatest-OBJCXX.mm`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LanguageStandards` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, message, add_executable, set_property`. Companion artifacts mentioned in-file: `StdLatest-OBJCXX.mm`. File snapshot: enable_language(OBJCXX) message(STATUS "CMAKE_OBJCXX_STANDARD_LATEST='${CMAKE_OBJCXX_STANDARD_LATEST}'") add_executable(StdLatest StdLatest-OBJCXX.mm)
