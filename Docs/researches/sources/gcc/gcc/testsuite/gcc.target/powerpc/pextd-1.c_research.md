# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pextd-1.c

## Purpose
This testcase executes a target-side regression test for `pextd-1.c`. It specifically probes the builtins __builtin_pextd; bit deposit/extract instruction selection. The file centers on `main`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_pextd`. Defines entry points/helpers: `main`. References external declarations: `abort`.

## Control Flow
`main` drives the test by computing results and aborting on mismatches. Failure paths terminate immediately through `abort`/`__builtin_abort`, so any mismatch becomes a hard test failure. The control flow includes 2 `for` loop(s), typically to validate each vector lane or array element.

## Dependencies
Effective-target gates: `power10_ok`, `lp64`. Compilation depends on options such as `-mdejagnu-cpu=power10`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. Runtime validation integrates with the execution harness rather than a standalone library API.

## Risks
Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change.

## Test/Build Signals
DejaGnu action: `run`, `link`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-mdejagnu-cpu=power10`. For `dg-do run` cases, any mismatch trips an abort and is treated as a hard runtime failure.
