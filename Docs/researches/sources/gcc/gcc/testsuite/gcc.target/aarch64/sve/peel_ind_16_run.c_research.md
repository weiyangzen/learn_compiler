# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/peel_ind_16_run.c

## Purpose
This runtime harness accompanies the corresponding `peel_ind` vectorizer regression by executing a source-level kernel and checking the observable result. Its purpose is to ensure that the loop remains semantically correct after whatever peeling, masking, or vectorization strategy GCC chooses.

## Important APIs/Data Structures
Important APIs and data structures are the tested `foo` kernel plus the arrays described by the harness. This file embeds the same PR123089 kernel for the no-hit case; the result checks depend on array contents and on `__builtin_abort` as the failure mechanism.

## Control Flow
The harness fills the array with ones, expects the returned value to equal `max`, and checks that the loop incremented from `START` onward without disturbing earlier elements.

## Dependencies
Dependencies are SVE-capable runtime targets selected by DejaGNU, the companion compile test or locally duplicated kernel, and ordinary C runtime support such as `malloc` in the heap-based cases. Includes seen here: No explicit include beyond built-in front-end support.. Directives: { dg-do run { target aarch64_sve_hw } }; { dg-options "-Ofast --param aarch64-autovec-preference=sve-only" }; { dg-additional-options "-msve-vector-bits=256" { target aarch64_sve256_hw } }; { dg-additional-options "-msve-vector-bits=128" { target aarch64_sve128_hw } }

## Integration Points
Each `_run.c` file integrates with a compile-time vectorizer oracle by proving that the optimized loop still produces correct memory contents or return values. Where the run file embeds its own copy of the kernel instead of using `#include`, it still mirrors the same logical scenario.

## Risks
The runtime checks are less sensitive to exact code shape than the compile oracles, but they can still be affected by target availability and by accidental divergence between embedded kernels and their compile-only companions.

## Test/Build Signals
Test signals are `dg-do run`, SVE hardware gating, and abort-based result validation tailored to the loop scenario in the file. File directives: { dg-do run { target aarch64_sve_hw } }; { dg-options "-Ofast --param aarch64-autovec-preference=sve-only" }; { dg-additional-options "-msve-vector-bits=256" { target aarch64_sve256_hw } }; { dg-additional-options "-msve-vector-bits=128" { target aarch64_sve128_hw } }

