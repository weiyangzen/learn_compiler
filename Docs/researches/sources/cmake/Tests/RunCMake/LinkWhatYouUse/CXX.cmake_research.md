# Research: sources/cmake/Tests/RunCMake/LinkWhatYouUse/CXX.cmake

## Purpose
This CMake script encodes a focused `LinkWhatYouUse` test case. It uses commands such as `enable_language, set, add_executable, target_link_libraries, add_library` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, set, add_executable, target_link_libraries, add_library`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `set, add_executable, target_link_libraries, add_library` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `main.c, foo.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkWhatYouUse` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, set, add_executable, target_link_libraries, add_library`. Companion artifacts mentioned in-file: `main.c, foo.c`. File snapshot: enable_language(CXX) set(CMAKE_LINK_WHAT_YOU_USE TRUE) add_executable(main main.cxx)
