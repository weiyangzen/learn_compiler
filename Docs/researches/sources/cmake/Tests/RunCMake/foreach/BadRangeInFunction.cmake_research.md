# Research: sources/cmake/Tests/RunCMake/foreach/BadRangeInFunction.cmake

## Purpose
- This script exercises one corner of CMake's `foreach()` parser or runtime semantics, especially `RANGE`, `ITEMS`, `LISTS`, or `ZIP_LISTS` combinations.
- Its role is to turn a language-lawyer edge case into a stable regression test with deterministic diagnostics or output.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `function()`, `foreach()`, `endforeach()`, `endfunction()`, `func()`.
- Notable variables or symbolic tokens present in the file: `RANGE`.

## Control Flow
- Control flow is driven by `foreach()` loops; local `function()` definitions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/foreach` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/foreach/BadRangeInFunction-result.txt`, `sources/cmake/Tests/RunCMake/foreach/BadRangeInFunction-stderr.txt`.

## Integration Points
- The main integration point is the `RunCMake/foreach` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Parser and control-structure tests can break when grammar diagnostics, policy defaults, or variable scope rules evolve.

## Test/Build Signals
- This artifact contributes to `RunCMake/foreach` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `function()`, `foreach()`, `endforeach()`, `endfunction()`, `func()` indicates whether the file contributes at configure time, script time, or post-build verification time.
