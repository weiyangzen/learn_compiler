# Research: sources/cmake/Tests/RunCMake/PositionIndependentCode/RunCMakeTest.cmake

## Purpose
Entry-point driver for the `PositionIndependentCode` RunCMake suite. It selects scenarios, sets generator- or platform-specific options, and invokes the shared harness for configure/build/check phases.

## Important APIs/Data Structures
- Key CMake commands: `include`, `run_cmake`, `set`, `if`, `find_program`, `endif`, `macro`, `run_cmake_command`, `unset`, `endmacro`, `run_cmake_target`, `check_executable`
- Notable variables/properties: `DPIE_SUPPORTED`, `OPTIONAL`, `PIE_SUPPORTED`, `NO_PIE_SUPPORTED`, `CMAKE_SYSTEM_NAME`, `MATCHES`, `BSD`, `READELF`, `NAMES`, `STREQUAL`, `OTOOL`, `AND`

## Control Flow
- Execution is linear CMake script evaluation across 74 lines. The dominant steps are the commands `include`, `run_cmake`, `set`, `if`, `find_program`, `endif` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`, `${RunCMake_BINARY_DIR}/PIESupported.cmake" OPTIONAL`, `${RunCMake_SOURCE_DIR}/PIE_validator.cmake`, `${RunCMake_BINARY_DIR}/CMP0083-build/Release/CMP0083_config.cmake`
- Listed sibling integration files: `CMakeLists.txt`

## Integration Points
- The primary integration point is the `PositionIndependentCode` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 74 lines and 63 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `CMakeLists.txt`
