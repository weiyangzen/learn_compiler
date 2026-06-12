# Research: sources/cmake/Tests/FindXercesC/Test/CMakeLists.txt

## Purpose
This file locates XercesC and wires the result into the test build; defines build targets such as test_xercesc_tgt, test_xercesc_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: XercesC::XercesC.
- Key CMake variables: XercesC_INCLUDE_DIRS, XercesC_LIBRARIES.
- Source/config inputs mentioned directly: main.cxx.

## Control Flow
- Starts by declaring the `TestFindXercesC CXX` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for XercesC before consumers are declared.
- Creates targets in sequence: test_xercesc_tgt, test_xercesc_var.
- Registers test entry points: test_xercesc_tgt, test_xercesc_var.

## Dependencies
- External package discovery depends on: XercesC.
- Linked/imported targets include: XercesC::XercesC.
- Local file dependencies referenced from this script: main.cxx.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_xercesc_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_xercesc_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindXercesC CXX`.
- Test registrations present: test_xercesc_tgt, test_xercesc_var.
- Build targets declared: test_xercesc_tgt, test_xercesc_var.
- Positive configuration requires `find_package` to resolve XercesC.
