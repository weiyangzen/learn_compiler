# Research: sources/cmake/Tests/FindTIFF/Test/CMakeLists.txt

## Purpose
This file locates TIFF and wires the result into the test build; defines build targets such as test_tiff_tgt, test_tiffxx_tgt, test_tiff_var, test_tiffxx_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_executable, target_link_libraries, target_compile_definitions, add_test, target_include_directories.
- Imported targets or namespaces referenced: TIFF::TIFF, TIFF::CXX.
- Key CMake variables: TIFF_VERSION, TIFF_INCLUDE_DIRS, TIFF_LIBRARIES.
- Source/config inputs mentioned directly: main.c, main.cxx.

## Control Flow
- Starts by declaring the `TestFindTIFF` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for TIFF before consumers are declared.
- Creates targets in sequence: test_tiff_tgt, test_tiffxx_tgt, test_tiff_var, test_tiffxx_var.
- Registers test entry points: test_tiff_tgt, test_tiffxx_tgt, test_tiff_var, test_tiffxx_var.

## Dependencies
- External package discovery depends on: TIFF.
- Linked/imported targets include: TIFF::TIFF, TIFF::CXX.
- Local file dependencies referenced from this script: main.c, main.cxx.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_tiff_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_tiff_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindTIFF`.
- Test registrations present: test_tiff_tgt, test_tiffxx_tgt, test_tiff_var, test_tiffxx_var.
- Build targets declared: test_tiff_tgt, test_tiffxx_tgt, test_tiff_var, test_tiffxx_var.
- Positive configuration requires `find_package` to resolve TIFF.
