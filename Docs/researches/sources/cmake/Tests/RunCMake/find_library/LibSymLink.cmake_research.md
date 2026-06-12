# Research: sources/cmake/Tests/RunCMake/find_library/LibSymLink.cmake

## Purpose
This CMake script defines or exercises the `LibSymLink` scenario in the `find_library` test area. It uses commands such as `list, file, find_library, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `list, file, find_library, message`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, SYMLINK_LIBRARY`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `list` and continues through `file, find_library, message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `list, file, find_library, message`. File snapshot: list(APPEND CMAKE_FIND_LIBRARY_PREFIXES lib) list(APPEND CMAKE_FIND_LIBRARY_SUFFIXES .a) file(MAKE_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/lib) file(CREATE_LINK "libsymlinked.a" "${CMAKE_CURRENT_BINARY_DIR}/lib/libsymlink.a" SYMBOLIC)
