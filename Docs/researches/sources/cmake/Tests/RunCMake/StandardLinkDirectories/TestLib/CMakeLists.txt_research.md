# Research: sources/cmake/Tests/RunCMake/StandardLinkDirectories/TestLib/CMakeLists.txt

## Purpose
Minimal top-level project file for the `StandardLinkDirectories` suite. It establishes the test project, enables required languages, and usually includes a case-specific `.cmake` fragment chosen by the harness.

## Important APIs/Data Structures
- Key CMake commands: `add_library`, `set_target_properties`
- Notable variables/properties: `SLD`, `PROPERTIES`, `ARCHIVE_OUTPUT_DIRECTORY`

## Control Flow
- Execution is linear CMake script evaluation across 2 lines. The dominant steps are the commands `add_library`, `set_target_properties` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.

## Integration Points
- The primary integration point is the `StandardLinkDirectories` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 2 lines and 2 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
