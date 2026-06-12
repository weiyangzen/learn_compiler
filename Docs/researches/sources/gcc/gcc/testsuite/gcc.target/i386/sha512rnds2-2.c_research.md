# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sha512rnds2-2.c

## Purpose
This is a runtime validation for the `-msha512` x86 intrinsic `_mm256_sha512rnds2_epi64`. It checks that GCC lowers the intrinsic correctly and that the generated instruction produces the same two-round state update as a scalar reference implementation.

## Important APIs/Data Structures
The file uses `union256i_q` and `union128i_q` from `sha512-check.h` to hold vector lanes and scalar array views. Key helpers are `ch`, `maj`, `s0`, and `s1`, which model SHA-512 boolean and rotate functions, plus `_mm256_sha512rnds2_epi64`.

## Control Flow
`sha512_test` initializes three vector inputs, calls the intrinsic, computes a scalar reference with `compute_sha512rnds2`, and aborts if `check_union256i_q` reports a mismatch. The reference routine unpacks lanes into SHA state words, performs exactly two rounds in a loop, and writes the expected packed result order.

## Dependencies
It depends on `sha512-check.h`, `<emmintrin.h>`, and `<immintrin.h>`. The harness and comparison helpers are external to this file.

## Integration Points
The test plugs into GCC's DejaGnu runtime flow through `dg-do run`, `dg-options "-O2 -msha512"`, and the effective-target gate `sha512`.

## Risks
The lane mapping is nontrivial; any misunderstanding of source lane order or result packing can cause false failures. The test also assumes the reference helper macros from `sha512-check.h` are correct.

## Test/Build Signals
Build signal: successful compilation with `-msha512`. Runtime signal: `abort()` only on semantic mismatch. Target gating prevents execution on machines without SHA-512 support.
