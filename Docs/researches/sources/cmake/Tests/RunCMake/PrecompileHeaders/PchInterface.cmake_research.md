# Research: sources/cmake/Tests/RunCMake/PrecompileHeaders/PchInterface.cmake

## Purpose
Case-specific CMake script for the `PrecompileHeaders` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `set`, `enable_language`, `add_library`, `target_include_directories`, `target_precompile_headers`, `if`, `set_property`, `endif`, `add_executable`, `target_link_libraries`, `enable_testing`, `add_test`
- Notable variables/properties: `CMAKE_INTERMEDIATE_DIR_STRATEGY`, `FULL`, `CACHE`, `STRING`, `FORCE`, `PUBLIC`, `CMAKE_C_COMPILER_ID`, `STREQUAL`, `MSVC`, `SOURCE`, `APPEND`, `PROPERTY`

## Control Flow
- Execution is linear CMake script evaluation across 25 lines. The dominant steps are the commands `set`, `enable_language`, `add_library`, `target_include_directories`, `target_precompile_headers`, `if` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `PchInterface-check.cmake`, `PchInterfaceShort-check.cmake`, `PchInterfaceShort.cmake`, `PchInterfaceUnity-check.cmake`

## Integration Points
- The primary integration point is the `PrecompileHeaders` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 25 lines and 20 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `PchInterface-check.cmake`, `PchInterfaceShort-check.cmake`, `PchInterfaceShort.cmake`, `PchInterfaceUnity-check.cmake`
