# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/peel_ind_11.c

## Purpose
This compile-only vectorizer regression tests alignment peeling with masking in scalable VLA mode. The goal is to lock down when GCC’s AArch64 SVE vectorizer should peel for alignment, when it should version, and when it should avoid peeling altogether.

## Important APIs/Data Structures
Important APIs and data structures are parameter `int *a`, vect dump scans for vectorization and forced peeling, and an assembler scan for predicate inversion with `not`. The real “data structure” under test is the vectorizer’s internal model of alignment, trip count, and masking for the loop.

## Control Flow
The loop searches for the first nonzero element in a runtime array slice. GCC is expected to combine masked execution with an aligned peeled prefix.

## Dependencies
Dependencies are the AArch64 SVE vectorizer, the `-msve-vector-bits` or `--param aarch64-autovec-preference=sve-only` settings encoded in the directives, and either tree dumps or assembler scans as the oracle. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-Ofast -msve-vector-bits=scalable --param aarch64-autovec-preference=sve-only -fdump-tree-vect-details" }; { dg-final { scan-tree-dump "LOOP VECTORIZED" "vect" } }; { dg-final { scan-tree-dump "Alignment of access forced using peeling" "vect" } }; { dg-final { scan-assembler {\tnot\tp[0-7]\.b, p[0-7]/z, p.*\n} } }

## Integration Points
Each `peel_ind_*.c` file integrates front-end loop semantics with the vectorizer’s alignment analysis and the AArch64 SVE code generator. The paired `_run.c` files validate the source-level result for the same or a closely related kernel.

## Risks
These tests are intentionally sensitive to vectorizer message wording and to low-level code shape such as predicate construction. That makes them strong regression tests, but it also means tuning or diagnostics changes can require synchronized test updates.

## Test/Build Signals
Test signals are compile-only scans over `vect` dumps and sometimes final assembler output. The oracle for this file is fully encoded in the `dg-final` directives: { dg-do compile }; { dg-options "-Ofast -msve-vector-bits=scalable --param aarch64-autovec-preference=sve-only -fdump-tree-vect-details" }; { dg-final { scan-tree-dump "LOOP VECTORIZED" "vect" } }; { dg-final { scan-tree-dump "Alignment of access forced using peeling" "vect" } }; { dg-final { scan-assembler {\tnot\tp[0-7]\.b, p[0-7]/z, p.*\n} } }

