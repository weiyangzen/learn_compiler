# Research: sources/cmake/Tests/CPackIFWGenerator/RunCPackVerifyResult.cmake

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
- `list()` is used directly in this file and drives the fixture behavior.
- `foreach()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `${CMAKE_COMMAND}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- The script launches an external tool, captures its outputs, and branches on the resulting exit code.
- It then scans generated files on disk to match expected strings, filenames, or structural artifacts.
- Any missing precondition or failed assertion aborts the script immediately with `FATAL_ERROR`.
- Iteration is used to apply the same check pattern across multiple inputs or generated outputs.

## Dependencies
- References sibling or external path ` tag_end REGEX [[</ProductImage>]])
list(LENGTH tag_start tag_start_size)
list(LENGTH tag_end tag_end_size)

if(NOT tag_start_size EQUAL 2)
  message(FATAL_ERROR ` as an input artifact.
- References sibling or external path ` tag_end REGEX [[</Image>]])
list(LENGTH tag_start tag_start_size)
list(LENGTH tag_end tag_end_size)

if(NOT tag_start_size EQUAL 2)
  message(FATAL_ERROR ` as an input artifact.
- References sibling or external path ` tag_end REGEX [[</Url>]])
list(LENGTH tag_start tag_start_size)
list(LENGTH tag_end tag_end_size)

if(NOT tag_start_size EQUAL 2)
  message(FATAL_ERROR ` as an input artifact.
- The file sits beside related fixture inputs such as `ApplicationIcon.png`, `BundleIcon.icns`, `CMakeLists.txt`, `SplashScreen.png`, `install.ico`.

## Integration Points
- This file participates in a CPack regression fixture and is integrated through the generated installer or package metadata.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.
- External command execution introduces environment dependence through path resolution, exit codes, and tool availability.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.
- The script treats on-disk artifact names and text fragments as verification signals.

