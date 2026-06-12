# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/peel_ind_4.c

## Purpose
This compile-only vectorizer regression tests alignment peeling for double-precision stores with a floating induction variable. The goal is to lock down when GCC’s AArch64 SVE vectorizer should peel for alignment, when it should version, and when it should avoid peeling altogether.

## Important APIs/Data Structures
Important APIs and data structures are pointer argument `double *x`, scalar induction `v += 5.0`, and an assembler scan for `ubfx` to form the aligned address. The real “data structure” under test is the vectorizer’s internal model of alignment, trip count, and masking for the loop.

## Control Flow
The loop overwrites `x[i]` from `START` to `END` with a simple arithmetic progression and relies on vector peeling to align the store stream.

## Dependencies
Dependencies are the AArch64 SVE vectorizer, the `-msve-vector-bits` or `--param aarch64-autovec-preference=sve-only` settings encoded in the directives, and either tree dumps or assembler scans as the oracle. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-Ofast -msve-vector-bits=256 -mtune=thunderx -fno-vect-cost-model" }; { dg-final { scan-assembler {\tubfx\t} } }

## Integration Points
Each `peel_ind_*.c` file integrates front-end loop semantics with the vectorizer’s alignment analysis and the AArch64 SVE code generator. The paired `_run.c` files validate the source-level result for the same or a closely related kernel.

## Risks
These tests are intentionally sensitive to vectorizer message wording and to low-level code shape such as predicate construction. That makes them strong regression tests, but it also means tuning or diagnostics changes can require synchronized test updates.

## Test/Build Signals
Test signals are compile-only scans over `vect` dumps and sometimes final assembler output. The oracle for this file is fully encoded in the `dg-final` directives: { dg-do compile }; { dg-options "-Ofast -msve-vector-bits=256 -mtune=thunderx -fno-vect-cost-model" }; { dg-final { scan-assembler {\tubfx\t} } }

