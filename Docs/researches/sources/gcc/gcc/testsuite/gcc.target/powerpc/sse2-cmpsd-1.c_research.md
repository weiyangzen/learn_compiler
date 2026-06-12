# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse2-cmpsd-1.c

## Purpose
This file is a PowerPC runtime regression test for the x86 intrinsic path around `_mm_cmp`, `_mm_loadu_pd`, `_mm_storeu_pd`. It verifies that GCC accepts the intrinsic through the x86 compatibility headers and lowers it to behavior that matches a scalar, bitwise, or manually modeled expectation on VSX-capable PowerPC targets.

## Important APIs/Data Structures
The primary APIs under test are `_mm_cmp`, `_mm_loadu_pd`, and `_mm_storeu_pd`. Important data types are `__m128d`, which carry the vector payload between setup, intrinsic execution, and validation. Validation flows through `checkVl`, allowing the file to compare the vector result against a scalar reference model. `math.h` classification helpers such as `isunordered` are part of the expected-value model, which matters for NaN-aware compare intrinsics.

## Control Flow
The local `TEST` function performs setup, calls either a small helper or the intrinsic directly, computes the expected result, and aborts if validation fails.

## Dependencies
Direct includes are `emmintrin.h` and `math.h`. Execution depends on Power8-class vector hardware (`p8vector_hw`) as declared by the DejaGnu target requirements. Several tests also request `-mdejagnu-cpu=power8` when the effective target lacks an explicit Power8 arch setting, which keeps the intrinsic lowering path aligned with the intended hardware baseline.

## Integration Points
Its external API surface is the GCC x86 intrinsic header it includes; the whole point is to verify those compatibility headers work correctly on the PowerPC backend. Result validation integrates with shared comparison helpers rather than printing diagnostics for the harness to parse.

## Risks
NaN-sensitive compare tests depend on `isunordered` mirroring the intrinsic semantics exactly; any mismatch in quiet/signaling or ordered/unordered interpretation will surface as a failure. Predicate tests are vulnerable to subtle lane-order and boolean-mask encoding mistakes because the expected result is usually modeled manually.

## Test/Build Signals
`dg-do run` marks this as a runtime regression test. Key build options are: /* { dg-options "-O3 -mvsx -Wno-psabi" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */. Target gating is explicit: /* { dg-require-effective-target p8vector_hw } */.
