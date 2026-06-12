# Research: sources/cmake/Tests/RunCMake/file-GET_RUNTIME_DEPENDENCIES/windows-unresolved.cmake

## Purpose
This CMake script defines or exercises the `windows-unresolved` scenario in the `file-GET_RUNTIME_DEPENDENCIES` test area. It uses commands such as `enable_language, file, add_library, target_link_libraries, install` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, file, add_library, target_link_libraries, install, message`. Key variables referenced: `CMAKE_BINARY_DIR, CMAKE_INSTALL_PREFIX`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `file, add_library, target_link_libraries, install, message` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `/testlib.c, /unresolved.c`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-GET_RUNTIME_DEPENDENCIES`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, file, add_library, target_link_libraries, install, message`. File snapshot: enable_language(C) file(WRITE "${CMAKE_BINARY_DIR}/testlib.c" "__declspec(dllimport) extern void unresolved(void);\n__declspec(dllexport) void testlib(void)\n{\n  unresolved();\n}\n") add_library(testlib SHARED "${CMAKE_BINARY_DIR}/testlib.c") file(WRITE "${CMAKE_BINARY_DIR}/unresolved.c" "__declspec(dllexport) void unresolved(void) {}\n")
