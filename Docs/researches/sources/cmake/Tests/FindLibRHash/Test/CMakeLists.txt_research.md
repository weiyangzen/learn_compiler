# Research: sources/cmake/Tests/FindLibRHash/Test/CMakeLists.txt

## Purpose
This file locates LibRHash and wires the result into the test build; defines build targets such as test_librhash_tgt, test_librhash_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, set, find_package, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: LibRHash::LibRHash.
- Key CMake variables: CMAKE_CURRENT_SOURCE_DIR, LibRHash_INCLUDE_DIRS, LibRHash_LIBRARIES.
- Source/config inputs mentioned directly: main.c.

## Control Flow
- Starts by declaring the `TestFindLibRHash C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for LibRHash before consumers are declared.
- Creates targets in sequence: test_librhash_tgt, test_librhash_var.
- Registers test entry points: test_librhash_tgt, test_librhash_var.

## Dependencies
- External package discovery depends on: LibRHash.
- Linked/imported targets include: LibRHash::LibRHash.
- Local file dependencies referenced from this script: main.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_librhash_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_librhash_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindLibRHash C`.
- Test registrations present: test_librhash_tgt, test_librhash_var.
- Build targets declared: test_librhash_tgt, test_librhash_var.
- Positive configuration requires `find_package` to resolve LibRHash.
