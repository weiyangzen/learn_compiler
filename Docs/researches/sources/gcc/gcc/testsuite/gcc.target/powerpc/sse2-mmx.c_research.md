# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse2-mmx.c

## Purpose
This file validates MMX intrinsic lowering on PowerPC by implementing a multiword unsigned addition routine with carry propagation in `__m64` chunks. The runtime test checks both the final carry bit and every 64-bit word of the computed sum.

## Important APIs/Data Structures
The primary APIs under test are `_mm_add_si64`, `_mm_and_si64`, `_mm_cmpeq_pi8`, `_mm_empty`, `_mm_or_si64`, `_mm_setzero_si64`, `_mm_srli_si64`, and `_mm_sub_si64`, with the file focused on the first listed intrinsic. Important data types are `__m64`, which carry the vector payload between setup, intrinsic execution, and validation. Validation flows through `check_data`, allowing the file to compare the vector result against a scalar reference model.

## Control Flow
The executable entrypoint comes from the included `*-check.h` harness, so this file contributes the `TEST` body rather than its own `main`. The local `TEST` function performs setup, calls either a small helper or the intrinsic directly, computes the expected result, and aborts if validation fails. It uses 2 explicit loops to sweep lanes, data rows, or mask cases instead of checking a single constant case. Failure handling is immediate through `abort`, which is standard for self-checking DejaGnu runtime tests.

## Dependencies
Direct includes are `sse2-check.h` and `mmintrin.h`. Execution depends on Power8-class vector hardware (`p8vector_hw`) as declared by the DejaGnu target requirements. Several tests also request `-mdejagnu-cpu=power8` when the effective target lacks an explicit Power8 arch setting, which keeps the intrinsic lowering path aligned with the intended hardware baseline.

## Integration Points
The file plugs into the shared `*-check.h` harness, which provides `main` and standardizes how the test function is invoked. Its external API surface is the GCC x86 intrinsic header it includes; the whole point is to verify those compatibility headers work correctly on the PowerPC backend. Result validation integrates with shared comparison helpers rather than printing diagnostics for the harness to parse.

## Risks
The MMX case must call `_mm_empty` before returning to floating-point code, so backend or test regressions around MMX state cleanup would be meaningful here.

## Test/Build Signals
`dg-do run` marks this as a runtime regression test. Key build options are: /* { dg-options "-O3 -mvsx" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */. Target gating is explicit: /* { dg-require-effective-target p8vector_hw } */.
