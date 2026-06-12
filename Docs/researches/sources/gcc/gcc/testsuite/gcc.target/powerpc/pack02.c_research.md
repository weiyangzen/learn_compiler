# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pack02.c

## Purpose
This testcase executes a target-side regression test for `pack02.c`. It specifically probes the builtins __builtin_pack_ibm128, __builtin_unpack_ibm128, __builtin_pack_longdouble, __builtin_unpack_longdouble; 128-bit/vector pack and unpack builtins. The file centers on `main`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_pack_ibm128`, `__builtin_unpack_ibm128`, `__builtin_pack_longdouble`, `__builtin_unpack_longdouble`. Defines entry points/helpers: `main`. Important macros/constants: `PACK`, `UNPACK`, `LDOUBLE`.

## Control Flow
`main` drives the test by computing results and aborting on mismatches. Failure paths terminate immediately through `abort`/`__builtin_abort`, so any mismatch becomes a hard test failure. The control flow includes 6 `for` loop(s), typically to validate each vector lane or array element.

## Dependencies
Headers: `<stddef.h>`, `<stdlib.h>`, `<math.h>`, `<stdio.h>`. Effective-target gates: `powerpc_fprs`, `longdouble128`. Compilation depends on options such as `-O2 -mhard-float`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. Runtime validation integrates with the execution harness rather than a standalone library API.

## Risks
Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change.

## Test/Build Signals
DejaGnu action: `run`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -mhard-float`. For `dg-do run` cases, any mismatch trips an abort and is treated as a hard runtime failure.
