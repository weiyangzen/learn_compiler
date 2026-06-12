# Research: sources/cmake/Tests/FindLTTngUST/Test/CMakeLists.txt

## Purpose
This file locates LTTngUST and wires the result into the test build; defines build targets such as test_tgt, test_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_definitions, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: LTTng::UST.
- Key CMake variables: LTTngUST_VERSION, LTTNGUST_HAS_TRACEF, LTTNGUST_HAS_TRACELOG, LTTNGUST_INCLUDE_DIRS, LTTNGUST_LIBRARIES.
- Source/config inputs mentioned directly: main.c.

## Control Flow
- Starts by declaring the `TestFindLTTngUST C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for LTTngUST before consumers are declared.
- Creates targets in sequence: test_tgt, test_var.
- Registers test entry points: test_tgt, test_var.

## Dependencies
- External package discovery depends on: LTTngUST.
- Linked/imported targets include: LTTng::UST.
- Local file dependencies referenced from this script: main.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindLTTngUST C`.
- Test registrations present: test_tgt, test_var.
- Build targets declared: test_tgt, test_var.
- Positive configuration requires `find_package` to resolve LTTngUST.
