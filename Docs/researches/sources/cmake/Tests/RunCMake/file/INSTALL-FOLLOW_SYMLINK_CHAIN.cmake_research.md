# Research: sources/cmake/Tests/RunCMake/file/INSTALL-FOLLOW_SYMLINK_CHAIN.cmake

## Purpose
This CMake script defines or exercises the `INSTALL-FOLLOW_SYMLINK_CHAIN` scenario in the `file` test area. It uses commands such as `file, set, foreach, string, list` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `file, set, foreach, string, list, if, message, endif, elseif, endforeach`. Key variables referenced: `CMAKE_BINARY_DIR, f, r, filename, resolved, syms, actual_syms`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `file` and continues through `set, foreach, string, list, if` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `/file1.txt, file1.txt, /dest1/file1.txt, /file2.txt, ../file2.txt, /file2/file2.txt, /file3.txt, /file4.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed. Larger fixtures and logs are harder to audit and may accumulate coupled assumptions.

## Test/Build Signals
Build/test activity is implied through commands `file, set, foreach, string, list, if`. File snapshot: file(MAKE_DIRECTORY "${CMAKE_BINARY_DIR}/dest1") file(TOUCH "${CMAKE_BINARY_DIR}/file1.txt") file(CREATE_LINK file1.txt "${CMAKE_BINARY_DIR}/file1.txt.sym" SYMBOLIC) file(TOUCH "${CMAKE_BINARY_DIR}/dest1/file1.txt.sym")
