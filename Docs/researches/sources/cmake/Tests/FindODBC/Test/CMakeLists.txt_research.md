# Research: sources/cmake/Tests/FindODBC/Test/CMakeLists.txt

## Purpose
This file locates ODBC and wires the result into the test build; defines build targets such as test_odbc_tgt, test_odbc_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: ODBC::ODBC.
- Key CMake variables: ODBC_INCLUDE_DIRS, ODBC_LIBRARIES.
- Source/config inputs mentioned directly: main.c.

## Control Flow
- Starts by declaring the `TestFindODBC C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for ODBC before consumers are declared.
- Creates targets in sequence: test_odbc_tgt, test_odbc_var.
- Registers test entry points: test_odbc_tgt, test_odbc_var.

## Dependencies
- External package discovery depends on: ODBC.
- Linked/imported targets include: ODBC::ODBC.
- Local file dependencies referenced from this script: main.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_odbc_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_odbc_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.
- Optional discovery paths may allow partial configuration success that hides missing features until later commands run.

## Test/Build Signals
- Configured under project declaration `TestFindODBC C`.
- Test registrations present: test_odbc_tgt, test_odbc_var.
- Build targets declared: test_odbc_tgt, test_odbc_var.
- Positive configuration requires `find_package` to resolve ODBC.
