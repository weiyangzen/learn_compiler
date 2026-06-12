# Research: sources/cmake/Tests/RunCMake/PrintHelpers/Properties.cmake

## Purpose
Case-specific CMake script for the `PrintHelpers` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `set_property`, `add_library`, `add_executable`, `target_link_libraries`, `include`, `cmake_print_properties`
- Notable variables/properties: `SOURCE`, `PROPERTY`, `LANGUAGE`, `COMPILE_DEFINITIONS`, `SOMETHING`, `STATIC`, `PUBLIC`, `TARGETS`, `PROPERTIES`, `LINKER_LANGUAGE`, `TYPE`, `SOURCES`

## Control Flow
- Execution is linear CMake script evaluation across 26 lines. The dominant steps are the commands `enable_language`, `set_property`, `add_library`, `add_executable`, `target_link_libraries`, `include` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `CMakePrintHelpers`
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `Properties-stdout.txt`, `PropertiesSources-stdout.cmake`, `PropertiesSources.cmake`

## Integration Points
- The primary integration point is the `PrintHelpers` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 26 lines and 20 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `Properties-stdout.txt`, `PropertiesSources-stdout.cmake`, `PropertiesSources.cmake`
