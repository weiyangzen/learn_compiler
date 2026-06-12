# Research: sources/cmake/Tests/FindXalanC/Test/CMakeLists.txt

## Purpose
This file locates XalanC and wires the result into the test build; defines build targets such as test_xalanc_tgt, test_xalanc_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: XalanC::XalanC.
- Key CMake variables: XalanC_INCLUDE_DIRS, XalanC_LIBRARIES.
- Source/config inputs mentioned directly: main.cxx.

## Control Flow
- Starts by declaring the `TestFindXalanC CXX` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for XalanC before consumers are declared.
- Creates targets in sequence: test_xalanc_tgt, test_xalanc_var.
- Registers test entry points: test_xalanc_tgt, test_xalanc_var.

## Dependencies
- External package discovery depends on: XalanC.
- Linked/imported targets include: XalanC::XalanC.
- Local file dependencies referenced from this script: main.cxx.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_xalanc_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_xalanc_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindXalanC CXX`.
- Test registrations present: test_xalanc_tgt, test_xalanc_var.
- Build targets declared: test_xalanc_tgt, test_xalanc_var.
- Positive configuration requires `find_package` to resolve XalanC.
