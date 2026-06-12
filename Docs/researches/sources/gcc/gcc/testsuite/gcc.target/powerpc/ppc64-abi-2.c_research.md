# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc64-abi-2.c

## Purpose
This testcase executes a target-side regression test for `ppc64-abi-2.c`. It specifically probes the builtins __builtin_frame_address. The file centers on `__attribute__`, `fnp_cvvvv`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_frame_address`. Defines entry points/helpers: `__attribute__`, `fnp_cvvvv`. References external declarations: `abort`, `my_mcount`.

## Control Flow
`main` drives the test by computing results and aborting on mismatches. Failure paths terminate immediately through `abort`/`__builtin_abort`, so any mismatch becomes a hard test failure.

## Dependencies
Headers: `<stdarg.h>`, `<signal.h>`, `<altivec.h>`, `<stdlib.h>`. Compilation depends on options such as `-O2 -fprofile -mprofile-kernel -maltivec -mabi=altivec -mno-pcrel`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. Runtime validation integrates with the execution harness rather than a standalone library API.

## Risks
Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change. Volatile operands are being used to pin expressions in place; backend cleanup changes can still affect the intended pattern.

## Test/Build Signals
DejaGnu action: `run`. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -fprofile -mprofile-kernel -maltivec -mabi=altivec -mno-pcrel`. For `dg-do run` cases, any mismatch trips an abort and is treated as a hard runtime failure.
