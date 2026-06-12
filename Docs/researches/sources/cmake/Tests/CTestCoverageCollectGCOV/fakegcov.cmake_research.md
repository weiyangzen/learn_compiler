# Research: sources/cmake/Tests/CTestCoverageCollectGCOV/fakegcov.cmake

## Purpose
acts as a stand-in `gcov` implementation so CTest coverage collection can be validated against predictable output.

## Important APIs/Data Structures
- `function()` is used directly in this file and drives the fixture behavior.
- `get_filename_component()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `endfunction()` is used directly in this file and drives the fixture behavior.
- `foreach()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `create_gcov_file()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `${gcda_full_path}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${gcda_name}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- It then scans generated files on disk to match expected strings, filenames, or structural artifacts.
- Iteration is used to apply the same check pattern across multiple inputs or generated outputs.

## Dependencies
- References sibling or external path `${CMAKE_SOURCE_DIR}/${gcov_name}` as an input artifact.
- The file sits beside related fixture inputs such as `test.cmake.in`.

## Integration Points
- This file feeds CTest behavior directly, either as configured test content or as a helper script used during dashboard-style execution.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.
- The script treats on-disk artifact names and text fragments as verification signals.

