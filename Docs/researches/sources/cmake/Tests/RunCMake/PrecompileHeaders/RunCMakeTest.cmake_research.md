# Research: sources/cmake/Tests/RunCMake/PrecompileHeaders/RunCMakeTest.cmake

## Purpose
Entry-point driver for the `PrecompileHeaders` RunCMake suite. It selects scenarios, sets generator- or platform-specific options, and invokes the shared harness for configure/build/check phases.

## Important APIs/Data Structures
- Key CMake commands: `include`, `function`, `set`, `run_cmake`, `run_cmake_command`, `endfunction`, `block`, `unset`, `endblock`, `if`, `endif`, `run_test`
- Notable variables/properties: `CMAKE_COMMAND`, `CMAKE_CTEST_COMMAND`, `ENV`, `CMAKE_DISABLE_PRECOMPILE_HEADERS`, `MATCHES`, `CMAKE_C_COMPILER_ID`, `STREQUAL`, `AND`, `CMAKE_C_COMPILER_VERSION`, `VERSION_GREATER_EQUAL`, `NOT`, `CMAKE_C_SIMULATE_ID`

## Control Flow
- Execution is linear CMake script evaluation across 41 lines. The dominant steps are the commands `include`, `function`, `set`, `run_cmake`, `run_cmake_command`, `endfunction` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`
- Listed sibling integration files: `CMakeLists.txt`

## Integration Points
- The primary integration point is the `PrecompileHeaders` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 41 lines and 38 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `CMakeLists.txt`
