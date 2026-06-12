# Research: sources/cmake/Tests/CTestCoverageCollectGCOV/TestProject/fake_run_time_gcda.cmake

## Purpose
simulates runtime-emitted `.gcda` coverage artifacts during the test step so the GCOV collection flow can be validated deterministically.

## Important APIs/Data Structures
- `execute_process()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `message()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `foreach()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `configure_file()` is used directly in this file and drives the fixture behavior.
- `endforeach()` is used directly in this file and drives the fixture behavior.
- `${MYEXECUTABLE}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${TARGETDIR}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${gcno_files}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- The script launches an external tool, captures its outputs, and branches on the resulting exit code.
- It then scans generated files on disk to match expected strings, filenames, or structural artifacts.
- Iteration is used to apply the same check pattern across multiple inputs or generated outputs.

## Dependencies
- References sibling or external path `${TARGETDIR}/*.gcno` as an input artifact.
- The file sits beside related fixture inputs such as `CMakeLists.txt`, `fake_compile_time_gcno.cmake`, `main.cpp`, `uncovered2.cpp`.

## Integration Points
- This file feeds CTest behavior directly, either as configured test content or as a helper script used during dashboard-style execution.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.
- External command execution introduces environment dependence through path resolution, exit codes, and tool availability.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.
- The script treats on-disk artifact names and text fragments as verification signals.

