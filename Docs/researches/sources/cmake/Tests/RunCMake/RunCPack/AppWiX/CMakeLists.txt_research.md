# Research: sources/cmake/Tests/RunCMake/RunCPack/AppWiX/CMakeLists.txt

## Purpose
Minimal top-level project file for the `RunCPack` suite. It establishes the test project, enables required languages, and usually includes a case-specific `.cmake` fragment chosen by the harness.

## Important APIs/Data Structures
- Key CMake commands: `cmake_minimum_required`, `project`, `add_library`, `add_executable`, `target_link_libraries`, `file`, `install`, `set`, `if`, `endif`, `include`, `cpack_add_install_type`
- Notable variables/properties: `VERSION`, `MAKE_DIRECTORY`, `CMAKE_CURRENT_BINARY_DIR`, `DIRECTORY`, `DESTINATION`, `COMPONENT`, `TARGETS`, `ARCHIVE`, `RUNTIME`, `FILES`, `CODE`, `CPACK_GENERATOR`

## Control Flow
- Execution is linear CMake script evaluation across 127 lines. The dominant steps are the commands `cmake_minimum_required`, `project`, `add_library`, `add_executable`, `target_link_libraries`, `file` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `CPack`

## Integration Points
- The primary integration point is the `RunCPack` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 127 lines and 96 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
