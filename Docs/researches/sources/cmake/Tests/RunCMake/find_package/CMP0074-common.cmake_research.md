# Research: sources/cmake/Tests/RunCMake/find_package/CMP0074-common.cmake

## Purpose
This CMake script defines or exercises the `CMP0074-common` scenario in the `find_package` test area. It uses commands such as `list, set, function, string, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Defined macros/functions: `PrintPath, CleanUpPackageRootTest, RunPackageRootTest`. Primary CMake commands: `list, set, function, string, message, endfunction, macro, unset, endmacro, PrintPath`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR, PackageRoot_BASE, path, label, out, Foo_ROOT, FOO_TEST_FILE_FOO, FOO_TEST_FILE_ZOT, FOO_TEST_PATH_FOO, FOO_TEST_PATH_ZOT`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `list` and continues through `set, function, string, message, endfunction` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_package`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `list, set, function, string, message, endfunction`. File snapshot: # (includer selects CMP0074) list(INSERT CMAKE_MODULE_PATH 0 ${CMAKE_CURRENT_SOURCE_DIR}/PackageRoot) set(PackageRoot_BASE ${CMAKE_CURRENT_SOURCE_DIR}/PackageRoot) function(PrintPath label path)
