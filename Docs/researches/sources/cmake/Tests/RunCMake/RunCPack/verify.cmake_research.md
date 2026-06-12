# Research: sources/cmake/Tests/RunCMake/RunCPack/verify.cmake

## Purpose
Helper/verification script for the `RunCPack` suite. It inspects generated files, target properties, package artifacts, or cache state after configure/build/install steps and turns mismatches into explicit CMake errors.

## Important APIs/Data Structures
- Key CMake commands: `if`, `list`, `file`, `foreach`, `message`, `execute_process`, `endif`, `endforeach`
- Notable variables/properties: `OSI`, `BSD`, `LICENSE`, `TRANSFORM`, `PREPEND`, `GLOB`, `RELATIVE`, `LISTS`, `STATUS`, `COMMAND`, `COMMAND_ERROR_IS_FATAL`, `ANY`

## Control Flow
- Execution is linear CMake script evaluation across 14 lines. The dominant steps are the commands `if`, `list`, `file`, `foreach`, `message`, `execute_process` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.

## Integration Points
- The primary integration point is the `RunCPack` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 14 lines and 13 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
