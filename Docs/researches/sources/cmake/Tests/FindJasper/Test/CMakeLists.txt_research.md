# Research: sources/cmake/Tests/FindJasper/Test/CMakeLists.txt

## Purpose
This file locates Jasper and wires the result into the test build; defines build targets such as test_jasper_tgt, test_jasper_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_definitions, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: Jasper::Jasper.
- Key CMake variables: Jasper_VERSION, JASPER_INCLUDE_DIRS, JASPER_LIBRARIES.
- Source/config inputs mentioned directly: main.c.

## Control Flow
- Starts by declaring the `TestFindJasper C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for Jasper before consumers are declared.
- Creates targets in sequence: test_jasper_tgt, test_jasper_var.
- Registers test entry points: test_jasper_tgt, test_jasper_var.

## Dependencies
- External package discovery depends on: Jasper.
- Linked/imported targets include: Jasper::Jasper.
- Local file dependencies referenced from this script: main.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_jasper_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_jasper_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.
- Optional discovery paths may allow partial configuration success that hides missing features until later commands run.

## Test/Build Signals
- Configured under project declaration `TestFindJasper C`.
- Test registrations present: test_jasper_tgt, test_jasper_var.
- Build targets declared: test_jasper_tgt, test_jasper_var.
- Positive configuration requires `find_package` to resolve Jasper.
