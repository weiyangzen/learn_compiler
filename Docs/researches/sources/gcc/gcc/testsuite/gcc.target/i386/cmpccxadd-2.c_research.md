# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cmpccxadd-2.c

## Purpose
This file checks lowering of the CMPCCXADD intrinsics on x86-64. It verifies that each condition-code selector drives the expected instruction mnemonic family in generated assembly.

## Important APIs/Data Structures
- Functions defined: `main`
- Builtins/intrinsics touched: `__builtin_cpu_supports`, `_cmpccxadd_epi32`, `_cmpccxadd_epi64`
- Key data structures: arrays `srcdest1[16]`, `srcdest2[16]`, `src3[16]`, `_srcdest1[16]`, `srcdest1_64[16]`, `srcdest2_64[16]`, `src3_64[16]`, `_srcdest1_64[16]`
- Included files: `stdlib.h`, `x86gprintrin.h`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `__builtin_cpu_supports`, `_cmpccxadd_epi32`, `_cmpccxadd_epi64` before returning success or triggering a failure path.

## Dependencies
- Headers/templates: `stdlib.h`, `x86gprintrin.h`
- Compiler options: `-O2 -mcmpccxadd`
- Target gating: `/* { dg-do run { target { ! ia32 } } } */`; `/* { dg-require-effective-target cmpccxadd } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- It exercises x86-specific interfaces such as `__builtin_cpu_supports`, `_cmpccxadd_epi32`, `_cmpccxadd_epi64`, coupling the test to backend builtin or intrinsic support.
- CPU-feature discovery paths tie the test to target feature tables and the libgcc/runtime view of x86 capabilities.

## Risks
- Runtime outcomes may depend on host CPU feature availability, library behavior, or floating-point environment details when the test is executed natively.

## Test/Build Signals
- Harness mode: `run`
- Primary options: `-O2 -mcmpccxadd`
- Effective-target requirements: `/* { dg-require-effective-target cmpccxadd } */`
