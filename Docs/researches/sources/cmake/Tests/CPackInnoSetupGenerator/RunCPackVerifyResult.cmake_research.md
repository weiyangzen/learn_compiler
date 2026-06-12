# Research: sources/cmake/Tests/CPackInnoSetupGenerator/RunCPackVerifyResult.cmake

## Purpose
runs `cpack` for this fixture and inspects the generated packaging artifacts to ensure generator-specific output matches expectations.

## Important APIs/Data Structures
- `execute_process()` captures `cpack` exit status, stdout, and stderr for explicit verification.
- `message()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `execute_process()` is used directly in this file and drives the fixture behavior.
- `else()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `${CMAKE_COMMAND}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CMAKE_CPACK_COMMAND}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CPackInnoSetupGenerator_BINARY_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${config}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- The script launches an external tool, captures its outputs, and branches on the resulting exit code.
- It then scans generated files on disk to match expected strings, filenames, or structural artifacts.
- Any missing precondition or failed assertion aborts the script immediately with `FATAL_ERROR`.

## Dependencies
- The file sits beside related fixture inputs such as `CMakeLists.txt`, `Code.pas`, `main.c`, `my_bitmap.bmp`, `my_file.txt`.

## Integration Points
- This file participates in a CPack regression fixture and is integrated through the generated installer or package metadata.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.
- External command execution introduces environment dependence through path resolution, exit codes, and tool availability.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.
- The script treats on-disk artifact names and text fragments as verification signals.

