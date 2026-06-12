# Research: sources/cmake/Tests/RunCMake/RunCMake.cmake

## Purpose
Shared RunCMake harness implementation. It drives configure/build/install command execution, loads expected stdout/stderr/result fixtures, normalizes platform-specific paths, and compares observed behavior against per-test golden files.

## Important APIs/Data Structures
- Key CMake commands: `foreach`, `if`, `message`, `endif`, `endforeach`, `function`, `set`, `return`, `unset`, `elseif`, `file`, `string`
- Notable variables/properties: `OSI`, `BSD`, `LICENSE`, `ITEMS`, `NOT`, `DEFINED`, `FATAL_ERROR`, `ENV`, `MATCHES`, `EXISTS`, `READ`, `REGEX`

## Control Flow
- Execution is linear CMake script evaluation across 392 lines. The dominant steps are the commands `foreach`, `if`, `message`, `endif`, `endforeach`, `function` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `${top_src}/${RunCMake-prep-file}`, `${top_src}/${test}-prep.cmake OPTIONAL`, `${top_src}/${RunCMake-check-file}`, `${top_src}/${test}-check.cmake OPTIONAL`

## Integration Points
- The primary integration point is the `RunCMake.cmake` suite runner and the shared `RunCMake.cmake` harness semantics.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 392 lines and 371 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
