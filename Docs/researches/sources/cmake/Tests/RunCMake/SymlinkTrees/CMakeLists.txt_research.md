# Research: sources/cmake/Tests/RunCMake/SymlinkTrees/CMakeLists.txt

## Purpose
Minimal top-level project file for the `SymlinkTrees` suite. It establishes the test project, enables required languages, and usually includes a case-specific `.cmake` fragment chosen by the harness.

## Important APIs/Data Structures
- Key CMake commands: `cmake_minimum_required`, `project`, `message`, `get_filename_component`, `if`, `enable_language`, `file`, `printf`, `print_source_c`, `print_source_h`, `print_binary_c`, `print_binary_h`
- Notable variables/properties: `VERSION`, `NONE`, `STATUS`, `CMAKE_SOURCE_DIR`, `CMAKE_BINARY_DIR`, `REALPATH`, `MATCHES`, `WRITE`, `PRIVATE`, `ALL`, `COMMAND`

## Control Flow
- Execution is linear CMake script evaluation across 52 lines. The dominant steps are the commands `cmake_minimum_required`, `project`, `message`, `get_filename_component`, `if`, `enable_language` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`

## Integration Points
- The primary integration point is the `SymlinkTrees` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 52 lines and 50 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`
