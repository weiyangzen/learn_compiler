# Research: sources/cmake/Tests/CTestLimitDashJ/CreateSleepDelete.cmake

## Purpose
implements a helper script that creates or cleans up timing-related artifacts used by the associated CTest concurrency test.

## Important APIs/Data Structures
- `if()` is used directly in this file and drives the fixture behavior.
- `message()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `get_filename_component()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `list()` is used directly in this file and drives the fixture behavior.
- `ctest_sleep()` is used directly in this file and drives the fixture behavior.
- `${CMAKE_CURRENT_LIST_FILE}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${self_dir}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${basefilename}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${ext}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- It then scans generated files on disk to match expected strings, filenames, or structural artifacts.
- Any missing precondition or failed assertion aborts the script immediately with `FATAL_ERROR`.

## Dependencies
- References sibling or external path `${self_dir}/${basefilename}.${ext}` as an input artifact.
- The file sits beside related fixture inputs such as `CMakeLists.txt`.

## Integration Points
- This file feeds CTest behavior directly, either as configured test content or as a helper script used during dashboard-style execution.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.
- The script treats on-disk artifact names and text fragments as verification signals.

