# Research: sources/cmake/Tests/CPackComponentsForAll/RunCPackVerifyResult.cmake

## Purpose
runs `cpack` for this fixture and inspects the generated packaging artifacts to ensure generator-specific output matches expectations.

## Important APIs/Data Structures
- `execute_process()` captures `cpack` exit status, stdout, and stderr for explicit verification.
- `cmake_policy()` is used directly in this file and drives the fixture behavior.
- `message()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `elseif()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `execute_process()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `else()` is used directly in this file and drives the fixture behavior.
- `${CMAKE_VERSION}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- The script launches an external tool, captures its outputs, and branches on the resulting exit code.
- It then scans generated files on disk to match expected strings, filenames, or structural artifacts.
- Any missing precondition or failed assertion aborts the script immediately with `FATAL_ERROR`.
- Iteration is used to apply the same check pattern across multiple inputs or generated outputs.

## Dependencies
- Includes `GNUInstallDirs` from CMake’s module path or the local fixture tree.
- The file sits beside related fixture inputs such as `CMakeLists.txt`, `MyLibCPackConfig-AllInOne.cmake.in`, `MyLibCPackConfig-IgnoreGroup.cmake.in`, `MyLibCPackConfig-OnePackPerGroup.cmake.in`, `license.txt`.

## Integration Points
- This file participates in a CPack regression fixture and is integrated through the generated installer or package metadata.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.
- External command execution introduces environment dependence through path resolution, exit codes, and tool availability.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.
- The script treats on-disk artifact names and text fragments as verification signals.

