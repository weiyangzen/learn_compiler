# Research: sources/cmake/Tests/RunCMake/RunCPack.cmake

## Purpose
Shared CPack-oriented harness wrapper that extends RunCMake execution with packaging-specific configure/build/package/verify steps for the `RunCPack` suite.

## Important APIs/Data Structures
- Key CMake commands: `include`, `set`, `run_cpack`, `function`, `cmake_parse_arguments`, `if`, `message`, `endif`, `elseif`, `else`, `string`, `list`
- Notable variables/properties: `OSI`, `BSD`, `LICENSE`, `CONFIG`, `GENERATORS`, `SAMPLE`, `BUILD`, `PACKAGE`, `NO_CPACK`, `NO_VERIFY`, `GLOB`, `VERIFY`

## Control Flow
- Execution is linear CMake script evaluation across 112 lines. The dominant steps are the commands `include`, `set`, `run_cpack`, `function`, `cmake_parse_arguments`, `if` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`

## Integration Points
- The primary integration point is the `RunCPack.cmake` suite runner and the shared `RunCMake.cmake` harness semantics.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 112 lines and 96 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
