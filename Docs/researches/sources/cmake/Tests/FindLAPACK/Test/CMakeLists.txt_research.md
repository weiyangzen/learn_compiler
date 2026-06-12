# Research: sources/cmake/Tests/FindLAPACK/Test/CMakeLists.txt

## Purpose
This file locates LAPACK and wires the result into the test build; defines build targets such as test_tgt, test_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, if, set, endif, add_executable, target_link_libraries, target_compile_definitions.
- Imported targets or namespaces referenced: LAPACK::LAPACK.
- Key CMake variables: BLA_SIZEOF_INTEGER, LAPACK_LIBRARIES.
- Source/config inputs mentioned directly: main.c.

## Control Flow
- Starts by declaring the `TestFindLAPACK C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for LAPACK before consumers are declared.
- Creates targets in sequence: test_tgt, test_var.
- Registers test entry points: test_tgt, test_var.

## Dependencies
- External package discovery depends on: LAPACK.
- Linked/imported targets include: LAPACK::LAPACK.
- Local file dependencies referenced from this script: main.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindLAPACK C`.
- Test registrations present: test_tgt, test_var.
- Build targets declared: test_tgt, test_var.
- Positive configuration requires `find_package` to resolve LAPACK.
