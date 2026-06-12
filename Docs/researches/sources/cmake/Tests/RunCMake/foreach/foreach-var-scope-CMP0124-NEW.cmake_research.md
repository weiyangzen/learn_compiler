# Research: sources/cmake/Tests/RunCMake/foreach/foreach-var-scope-CMP0124-NEW.cmake

## Purpose
- This script exercises one corner of CMake's `foreach()` parser or runtime semantics, especially `RANGE`, `ITEMS`, `LISTS`, or `ZIP_LISTS` combinations.
- Its role is to turn a language-lawyer edge case into a stable regression test with deterministic diagnostics or output.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `cmake_policy()`, `foreach()`, `endforeach()`, `if()`, `message()`, `endif()`, `set()`.
- Notable variables or symbolic tokens present in the file: `SET`, `CMP0124`, `NEW`, `VAR`, `DEFINED`, `SEND_ERROR`, `LIST1`, `LIST2`, `VAR1_1`, `VAR1_2`.

## Control Flow
- Control flow is driven by `if()` branches; `foreach()` loops; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/foreach` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/foreach/foreach-ITEMS-multiple-iter-vars-test-result.txt`, `sources/cmake/Tests/RunCMake/foreach/foreach-ITEMS-multiple-iter-vars-test-stderr.txt`, `sources/cmake/Tests/RunCMake/foreach/foreach-ITEMS-multiple-iter-vars-test.cmake`, `sources/cmake/Tests/RunCMake/foreach/foreach-ITEMS-with-ZIP_LISTS-mix-test-result.txt`.

## Integration Points
- The main integration point is the `RunCMake/foreach` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Parser and control-structure tests can break when grammar diagnostics, policy defaults, or variable scope rules evolve.

## Test/Build Signals
- This artifact contributes to `RunCMake/foreach` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include SEND_ERROR: Variable 'VAR' unexpectedly defined.; SEND_ERROR: Variables 'VAR1_1' or 'VAR1_2' unexpectedly defined.; SEND_ERROR: Variable 'VAR2' not defined or wrong value., showing that the script encodes its own pass/fail conditions.
- Command usage such as `cmake_policy()`, `foreach()`, `endforeach()`, `if()`, `message()`, `endif()` indicates whether the file contributes at configure time, script time, or post-build verification time.
