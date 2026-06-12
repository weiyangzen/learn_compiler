# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vpcompressb-2.c

## Purpose

This file is a GCC target runtime test for the AVX-512 operation encoded by `avx512f-vpcompressb-2.c`.

It computes a scalar reference result in C, executes the matching intrinsic sequence, and aborts on any lane-level mismatch so the testsuite can validate semantic correctness, not just instruction spelling.

## Important APIs/Data Structures

The main callable surface is the intrinsic family exercised in `TEST`: `INTRINSIC(_mask_compress_epi8)`, `INTRINSIC(_mask_compressstoreu_epi8)`, `INTRINSIC(_maskz_compress_epi8)`

Important data structures are the helper-provided `UNION_TYPE` vector overlays used to address the same register values as both vector objects and scalar arrays: `UNION_TYPE(AVX512F_LEN, i_b)`.

Key macros define lane counts, masks, or immediates for the reference model, including `#define AVX512F`, `#define AVX512VBMI2`, `#define SIZE (AVX512F_LEN / 8)`.

The file also relies on testsuite helper macros/functions such as `DEFAULT_VALUE`, `INTRINSIC`, `MASK_MERGE`, `MASK_VALUE`, `MASK_ZERO`, `UNION_CHECK`, `checkVc` to merge masked lanes, zero masked-off results, and compare vectors.

## Control Flow

Control flow follows the same template throughout the file: initialize source and destination arrays, compute expected output in `CALC`, run the intrinsic variants in `TEST`, then compare each produced vector or memory buffer against the reference model.

Validation is fail-fast: the file calls `abort()` 3 time(s) so any deviation becomes an immediate testsuite failure.

Masked forms are checked in stages: full-width reference generation happens first, then helper macros transform that reference into merge-masked or zero-masked expectations before comparison.

## Dependencies

Direct source dependencies are `stdio.h`, `avx512f-helper.h`, `avx512f-mask-type.h`, `x86intrin.h`.

Harness dependencies come from DejaGnu directives for run mode, options, and effective-target filtering: `dg-do run `, `dg-options "-O2 -mavx512vbmi2" `, `dg-require-effective-target avx512vbmi2 `.

## Integration Points

The file integrates three layers of GCC support at once: intrinsic declarations from the x86 headers, code generation for the requested ISA extensions, and execution on hardware or simulators that satisfy the effective-target gate.

Feature-selection macros in the file widen that integration point beyond baseline AVX-512F, ensuring the helper framework and harness agree on the additional extension being exercised.

When a store intrinsic is present, the test also checks the memory side effects of lowering, not just register-return values.

## Risks

The reference model is handwritten per file, so the main risk is a shared logic bug between the intended operation and the scalar emulation; such a mistake would hide backend defects behind a bad oracle.

Mask semantics are a common edge: merge and zero forms depend on the correct lane count and mask width, so off-by-one errors in `SIZE`, `MASK`, or population-count logic can produce false positives or false negatives.

## Test/Build Signals

Build signal: the file is marked `dg-do run` with target-specific `dg-options`, so the testsuite compiles and executes it instead of stopping at assembly inspection.

Execution is gated on effective target support for `avx512vbmi2`.

Test signal: success is silent, while any mismatch reaches `abort()` and fails the run.
