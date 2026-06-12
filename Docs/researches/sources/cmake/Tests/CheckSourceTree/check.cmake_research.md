# Research: sources/cmake/Tests/CheckSourceTree/check.cmake

## Purpose
performs repository tree checks invoked by the surrounding test so source-layout invariants can be validated through CTest.

## Important APIs/Data Structures
- `if()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `execute_process()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `message()` is used directly in this file and drives the fixture behavior.
- `${CMake_SOURCE_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${known_files}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${GIT_EXECUTABLE}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${output}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${result}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- The script launches an external tool, captures its outputs, and branches on the resulting exit code.
- It then scans generated files on disk to match expected strings, filenames, or structural artifacts.
- Any missing precondition or failed assertion aborts the script immediately with `FATAL_ERROR`.

## Dependencies
- References sibling or external path `${CMake_SOURCE_DIR}/Tests/Java/hs_err_pid*.log` as an input artifact.
- References sibling or external path `${CMake_SOURCE_DIR}/Tests/JavaExportImport/InstallExport/hs_err_pid*.log` as an input artifact.
- References sibling or external path `${CMake_SOURCE_DIR}/Tests/JavaNativeHeaders/hs_err_pid*.log` as an input artifact.
- The file sits beside related fixture inputs such as `CMakeLists.txt`.

## Integration Points
- The file integrates locally with its sibling `CMakeLists.txt` or test script, which determines when it is built, run, or inspected.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.
- External command execution introduces environment dependence through path resolution, exit codes, and tool availability.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.
- The script treats on-disk artifact names and text fragments as verification signals.

