# Research: sources/cmake/Tests/FindJPEG/Test/CMakeLists.txt

## Purpose
This file locates JPEG and wires the result into the test build; defines build targets such as test_jpeg_tgt, test_jpeg_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_definitions, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: JPEG::JPEG.
- Key CMake variables: JPEG_VERSION, JPEG_INCLUDE_DIRS, JPEG_LIBRARIES.
- Source/config inputs mentioned directly: main.c.

## Control Flow
- Starts by declaring the `TestFindJPEG C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for JPEG before consumers are declared.
- Creates targets in sequence: test_jpeg_tgt, test_jpeg_var.
- Registers test entry points: test_jpeg_tgt, test_jpeg_var.

## Dependencies
- External package discovery depends on: JPEG.
- Linked/imported targets include: JPEG::JPEG.
- Local file dependencies referenced from this script: main.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_jpeg_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_jpeg_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.
- Optional discovery paths may allow partial configuration success that hides missing features until later commands run.

## Test/Build Signals
- Configured under project declaration `TestFindJPEG C`.
- Test registrations present: test_jpeg_tgt, test_jpeg_var.
- Build targets declared: test_jpeg_tgt, test_jpeg_var.
- Positive configuration requires `find_package` to resolve JPEG.
