# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse3-movddup.c

## Purpose
This file is a PowerPC runtime regression test for the x86 intrinsic path around `_mm_load_pd`, `_mm_load_sd`, `_mm_loaddup_pd`, `_mm_loadu_pd`. It verifies that GCC accepts the intrinsic through the x86 compatibility headers and lowers it to behavior that matches a scalar, bitwise, or manually modeled expectation on VSX-capable PowerPC targets.

## Important APIs/Data Structures
The primary APIs under test are `_mm_load_pd`, `_mm_load_sd`, `_mm_loaddup_pd`, `_mm_loadu_pd`, `_mm_movedup_pd`, `_mm_mul_pd`, and `_mm_storeu_pd`. Important data types are `__m128d`, which carry the vector payload between setup, intrinsic execution, and validation. The file performs its own validation with direct comparisons followed by `abort ()`, so the result format is intentionally minimal and binary.

## Control Flow
The local `TEST` function performs setup, calls either a small helper or the intrinsic directly, computes the expected result, and aborts if validation fails. It uses 2 explicit loops to sweep lanes, data rows, or mask cases instead of checking a single constant case. Failure handling is immediate through `abort`, which is standard for self-checking DejaGnu runtime tests.

## Dependencies
Direct includes are `pmmintrin.h`. Execution depends on Power8-class vector hardware (`p8vector_hw`) as declared by the DejaGnu target requirements. Several tests also request `-mdejagnu-cpu=power8` when the effective target lacks an explicit Power8 arch setting, which keeps the intrinsic lowering path aligned with the intended hardware baseline.

## Integration Points
Its external API surface is the GCC x86 intrinsic header it includes; the whole point is to verify those compatibility headers work correctly on the PowerPC backend.

## Risks
Lane-rearrangement tests depend on exact element ordering; they are good at catching endian or lane-index translation bugs but can be hard to debug when only one lane is wrong.

## Test/Build Signals
`dg-do run` marks this as a runtime regression test. Key build options are: /* { dg-options "-O3 -mvsx -Wno-psabi" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */. Target gating is explicit: /* { dg-require-effective-target p8vector_hw } */.
