# Research: sources/cmake/Tests/FindLibUV/Test/CMakeLists.txt

## Purpose
This file locates LibUV and wires the result into the test build; defines build targets such as test_libuv_tgt, test_libuv_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, set, find_package, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: LibUV::LibUV.
- Key CMake variables: CMAKE_CURRENT_SOURCE_DIR, LibUV_INCLUDE_DIRS, LibUV_LIBRARIES.
- Source/config inputs mentioned directly: main.c.

## Control Flow
- Starts by declaring the `TestFindLibUV C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for LibUV before consumers are declared.
- Creates targets in sequence: test_libuv_tgt, test_libuv_var.
- Registers test entry points: test_libuv_tgt, test_libuv_var.

## Dependencies
- External package discovery depends on: LibUV.
- Linked/imported targets include: LibUV::LibUV.
- Local file dependencies referenced from this script: main.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_libuv_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_libuv_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindLibUV C`.
- Test registrations present: test_libuv_tgt, test_libuv_var.
- Build targets declared: test_libuv_tgt, test_libuv_var.
- Positive configuration requires `find_package` to resolve LibUV.
