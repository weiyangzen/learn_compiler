# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse4_1-floorsd.c

## Purpose
This file is a PowerPC runtime regression test for the x86 intrinsic path around `_mm_floor_sd`. It verifies that GCC accepts the intrinsic through the x86 compatibility headers and lowers it to behavior that matches a scalar, bitwise, or manually modeled expectation on VSX-capable PowerPC targets.

## Important APIs/Data Structures
The primary APIs under test are `_mm_floor_sd`. Important data types are `__m128d`, which carry the vector payload between setup, intrinsic execution, and validation.

## Control Flow
The file organizes the check around a small set of helper functions plus a final validation step that aborts on mismatch.

## Dependencies
Direct includes are `smmintrin.h`, `sse4_1-round-data.h`, and `sse4_1-round2.h`. Execution depends on Power8-class vector hardware (`p8vector_hw`) as declared by the DejaGnu target requirements. Several tests also request `-mdejagnu-cpu=power8` when the effective target lacks an explicit Power8 arch setting, which keeps the intrinsic lowering path aligned with the intended hardware baseline.

## Integration Points
Its external API surface is the GCC x86 intrinsic header it includes; the whole point is to verify those compatibility headers work correctly on the PowerPC backend.

## Risks
Conversion and rounding checks are sensitive to boundary values, tie handling, and the difference between current-direction and explicit rounding modes.

## Test/Build Signals
`dg-do run` marks this as a runtime regression test. Key build options are: /* { dg-options "-O2 -mvsx -Wno-psabi" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */. Target gating is explicit: /* { dg-require-effective-target p8vector_hw } */.
