# Research: sources/cmake/Tests/RunCMake/PrecompileHeaders/PchIncludedOneLanguage.cmake

## Purpose
Case-specific CMake script for the `PrecompileHeaders` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `set`, `enable_language`, `if`, `add_definitions`, `endif`, `add_executable`, `target_precompile_headers`, `enable_testing`, `add_test`
- Notable variables/properties: `CMAKE_INTERMEDIATE_DIR_STRATEGY`, `FULL`, `CACHE`, `STRING`, `FORCE`, `CXX`, `CMAKE_CXX_COMPILE_OPTIONS_USE_PCH`, `DHAVE_PCH_SUPPORT`, `PRIVATE`, `COMPILE_LANGUAGE`, `CMAKE_CURRENT_SOURCE_DIR`, `NAME`

## Control Flow
- Execution is linear CMake script evaluation across 19 lines. The dominant steps are the commands `set`, `enable_language`, `if`, `add_definitions`, `endif`, `add_executable` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`

## Integration Points
- The primary integration point is the `PrecompileHeaders` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 19 lines and 14 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`
