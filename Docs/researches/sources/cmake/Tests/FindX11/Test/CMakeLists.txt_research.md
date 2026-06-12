# Research: sources/cmake/Tests/FindX11/Test/CMakeLists.txt

## Purpose
This file locates X11 and wires the result into the test build; defines build targets such as test_tgt_${component}, test_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, function, if, message, return, endif, add_executable.
- Key CMake variables: component, have_var, ${have_var, X11_FOUND, X11_INCLUDE_DIRS, X11_LIBRARIES, lib, X11_${lib, x11_components.
- Source/config inputs mentioned directly: main.c.

## Control Flow
- Starts by declaring the `TestFindX11 C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for X11 before consumers are declared.
- Creates targets in sequence: test_tgt_${component}, test_var.
- Registers test entry points: test_tgt_${component}, test_var.

## Dependencies
- External package discovery depends on: X11.
- Local file dependencies referenced from this script: main.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_tgt_${component}` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_tgt_${component}` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindX11 C`.
- Test registrations present: test_tgt_${component}, test_var.
- Build targets declared: test_tgt_${component}, test_var.
- Positive configuration requires `find_package` to resolve X11.
