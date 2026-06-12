# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/peel_ind_1.c

## Purpose
This compile-only vectorizer regression tests alignment peeling for a store loop with an induction value `v += 5` starting at index 1. The goal is to lock down when GCC’s AArch64 SVE vectorizer should peel for alignment, when it should version, and when it should avoid peeling altogether.

## Important APIs/Data Structures
Important APIs and data structures are store into global `x[N]` with scalar induction `v`; assembly scans for an aligned anchor address, `index ... #-5, #5`, and a first-iteration mask created with `not`. The real “data structure” under test is the vectorizer’s internal model of alignment, trip count, and masking for the loop.

## Control Flow
The loop writes `x[i] = v` from `START` to `END`, relying on vector peeling so only the tail of the first vector is active while the store address becomes aligned.

## Dependencies
Dependencies are the AArch64 SVE vectorizer, the `-msve-vector-bits` or `--param aarch64-autovec-preference=sve-only` settings encoded in the directives, and either tree dumps or assembler scans as the oracle. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-O3 -msve-vector-bits=256 -mtune=thunderx" }; { dg-final { scan-assembler {\t(adrp|adr)\tx[0-9]+, (x|\.LANCHOR0)\n} } }; { dg-final { scan-assembler {\tindex\tz[0-9]+\.s, #-5, #5\n} } }; { dg-final { scan-assembler {\tptrue\t(p[0-9]+\.b), vl1\n.*\tnot\tp[0-7]\.b, p[0-7]/z, \1\n} } }

## Integration Points
Each `peel_ind_*.c` file integrates front-end loop semantics with the vectorizer’s alignment analysis and the AArch64 SVE code generator. The paired `_run.c` files validate the source-level result for the same or a closely related kernel.

## Risks
These tests are intentionally sensitive to vectorizer message wording and to low-level code shape such as predicate construction. That makes them strong regression tests, but it also means tuning or diagnostics changes can require synchronized test updates.

## Test/Build Signals
Test signals are compile-only scans over `vect` dumps and sometimes final assembler output. The oracle for this file is fully encoded in the `dg-final` directives: { dg-do compile }; { dg-options "-O3 -msve-vector-bits=256 -mtune=thunderx" }; { dg-final { scan-assembler {\t(adrp|adr)\tx[0-9]+, (x|\.LANCHOR0)\n} } }; { dg-final { scan-assembler {\tindex\tz[0-9]+\.s, #-5, #5\n} } }; { dg-final { scan-assembler {\tptrue\t(p[0-9]+\.b), vl1\n.*\tnot\tp[0-7]\.b, p[0-7]/z, \1\n} } }

