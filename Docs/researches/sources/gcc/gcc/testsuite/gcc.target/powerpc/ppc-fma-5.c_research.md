# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-fma-5.c

## Purpose
This testcase executes a target-side regression test for `ppc-fma-5.c`. It specifically probes the builtins __builtin_fma, __builtin_abort, __builtin_fmaf; fused multiply-add code generation. The file centers on `main`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_fma`, `__builtin_abort`, `__builtin_fmaf`. Defines entry points/helpers: `main`.

## Control Flow
`main` drives the test by computing results and aborting on mismatches. Failure paths terminate immediately through `abort`/`__builtin_abort`, so any mismatch becomes a hard test failure.

## Dependencies
Effective-target gates: `powerpc_fprs`. Compilation depends on options such as `-O2 -mdejagnu-cpu=power5 -std=c99`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. Runtime validation integrates with the execution harness rather than a standalone library API.

## Risks
Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change.

## Test/Build Signals
DejaGnu action: `run`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -mdejagnu-cpu=power5 -std=c99`. For `dg-do run` cases, any mismatch trips an abort and is treated as a hard runtime failure.
