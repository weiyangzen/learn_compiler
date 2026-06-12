# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc64-abi-dfp-1.c

## Purpose
This testcase executes a target-side regression test for `ppc64-abi-dfp-1.c`. It specifically probes the builtins __builtin_frame_address. The file centers on `__attribute__`, `main`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_frame_address`. Defines entry points/helpers: `__attribute__`, `main`. References external declarations: `abort`, `func0_asm`, `func1_asm`, `func2_asm`, `func3_asm`, `func4_asm`, `func5_asm`, `func6_asm`. Important macros/constants: `FAILURE`.

## Control Flow
`main` drives the test by computing results and aborting on mismatches. Failure paths terminate immediately through `abort`/`__builtin_abort`, so any mismatch becomes a hard test failure. Helper routines isolate patterns while `main` or the DejaGnu harness provides the final pass/fail decision.

## Dependencies
Headers: `<stdio.h>`. Compilation depends on options such as `-std=gnu99 -O2 -fno-strict-aliasing`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. Runtime validation integrates with the execution harness rather than a standalone library API.

## Risks
Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change.

## Test/Build Signals
DejaGnu action: `run`. The directives pin optimization/subtarget options to make codegen reproducible: `-std=gnu99 -O2 -fno-strict-aliasing`. For `dg-do run` cases, any mismatch trips an abort and is treated as a hard runtime failure.
