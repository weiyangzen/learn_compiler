# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/peel_ind_14.c

## Purpose
This compile-only vectorizer regression tests PR123089 overflow-sensitive vectorization for an unsigned-char loop index with early exit. The goal is to lock down when GCC’s AArch64 SVE vectorizer should peel for alignment, when it should version, and when it should avoid peeling altogether.

## Important APIs/Data Structures
Important APIs and data structures are function `foo(unsigned char n, int *x)`, pragma `unroll 0`, and a vect dump scan for `loop vectorized`. The real “data structure” under test is the vectorizer’s internal model of alignment, trip count, and masking for the loop.

## Control Flow
The loop starts at 2, increments elements until it sees zero, and returns either the hit index or the final induction value. The point is that vectorization must cope with narrow induction types without overflow mistakes.

## Dependencies
Dependencies are the AArch64 SVE vectorizer, the `-msve-vector-bits` or `--param aarch64-autovec-preference=sve-only` settings encoded in the directives, and either tree dumps or assembler scans as the oracle. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-Ofast --param aarch64-autovec-preference=sve-only -fdump-tree-vect-details" }; { dg-additional-options "-msve-vector-bits=256" { target aarch64_sve256_hw } }; { dg-additional-options "-msve-vector-bits=128" { target aarch64_sve128_hw } }; { dg-final { scan-tree-dump "loop vectorized" "vect" } }

## Integration Points
Each `peel_ind_*.c` file integrates front-end loop semantics with the vectorizer’s alignment analysis and the AArch64 SVE code generator. The paired `_run.c` files validate the source-level result for the same or a closely related kernel.

## Risks
These tests are intentionally sensitive to vectorizer message wording and to low-level code shape such as predicate construction. That makes them strong regression tests, but it also means tuning or diagnostics changes can require synchronized test updates.

## Test/Build Signals
Test signals are compile-only scans over `vect` dumps and sometimes final assembler output. The oracle for this file is fully encoded in the `dg-final` directives: { dg-do compile }; { dg-options "-Ofast --param aarch64-autovec-preference=sve-only -fdump-tree-vect-details" }; { dg-additional-options "-msve-vector-bits=256" { target aarch64_sve256_hw } }; { dg-additional-options "-msve-vector-bits=128" { target aarch64_sve128_hw } }; { dg-final { scan-tree-dump "loop vectorized" "vect" } }

