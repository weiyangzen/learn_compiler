# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/builtins-pr107565.c

## Purpose
This file is a GCC analyzer testsuite input focused on target builtin modeling for hardware intrinsics that write through pointer arguments or special registers. It encodes the scenario through `hardware_rand16`, `hardware_rand32`, `hardware_rand64`. The expected signal is expressed through diagnostics such as `"uninit"`; `"uninit"`; `"uninit"`.

## Important APIs/Data Structures
Defined functions: `hardware_rand16`, `hardware_rand32`, `hardware_rand64`. Notable called APIs/builtins: `__builtin_ia32_rdrand16_step`, `__builtin_ia32_rdrand32_step`, `__builtin_ia32_rdrand64_step`.

## Control Flow
The scenario is split across 3 defined functions, led by `hardware_rand16`, `hardware_rand32`, `hardware_rand64`. Control flow uses 3 `while` constructs to force distinct analyzer states.

## Dependencies
Build behavior depends on explicit options: `"-mrdrnd"`.

## Integration Points
DejaGnu expectations are attached inline through `dg-bogus` directives.

## Risks
Primary regression risk is loss of precision around uninitialized read, which would show up as missing warnings, changed note paths, or new false positives. `dg-bogus` expectations mean over-reporting is a first-class failure mode.

## Test/Build Signals
dg-additional-options: `"-mrdrnd"`. dg-bogus: `"uninit"`; `"uninit"`; `"uninit"`.
