# Research: sources/cmake/Tests/FindIconv/Test/CMakeLists.txt

## Purpose
This file locates Iconv and wires the result into the test build; defines build targets such as test_iconv_tgt, test_iconv_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_executable, target_link_libraries, target_compile_features, add_test, target_include_directories.
- Imported targets or namespaces referenced: Iconv::Iconv.
- Key CMake variables: Iconv_INCLUDE_DIRS, Iconv_LIBRARIES.
- Source/config inputs mentioned directly: main.cxx.

## Control Flow
- Starts by declaring the `TestFindIconv CXX` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for Iconv before consumers are declared.
- Creates targets in sequence: test_iconv_tgt, test_iconv_var.
- Registers test entry points: test_iconv_tgt, test_iconv_var.

## Dependencies
- External package discovery depends on: Iconv.
- Linked/imported targets include: Iconv::Iconv.
- Local file dependencies referenced from this script: main.cxx.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_iconv_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_iconv_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindIconv CXX`.
- Test registrations present: test_iconv_tgt, test_iconv_var.
- Build targets declared: test_iconv_tgt, test_iconv_var.
- Positive configuration requires `find_package` to resolve Iconv.
