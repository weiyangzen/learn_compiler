# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vbmi-vpermi2b-2.c

## Purpose
- This is a run-time regression test that executes the generated code under the testsuite harness and validates observable results.
- It targets the instruction or semantic family implied by the file name `avx512vbmi-vpermi2b-2.c` through local expressions and directives.
- Masked merge and/or mask-zero forms are part of the expected coverage.

## Important APIs/Data Structures
- Key data structures and types include `MASK_TYPE`; these encode vector lanes, masks, or helper unions used for exact lane-by-lane comparisons.
- Preprocessor configuration is part of the contract: `AVX512VBMI`, `SIZE` select helper behavior, lane counts, or target-specific paths.

## Control Flow
- Named control points are `CALC`, `for`, `TEST`.
- Explicit control flow appears as 3 loop(s) and 1 conditional branch(es), typically to emulate per-lane behavior, apply mask semantics, or verify results.
- Failure is reported through `abort()` at 1 site(s), which is the decisive run-time oracle for dg-run cases.

## Dependencies
- Compilation depends on `-O2 -mavx512vbmi` so the intended ISA subset, optimization pipeline, and any dump generation are active.
- Target gating is explicit via `dg-require-effective-target avx512vbmi`.
- Direct includes are `avx512f-helper.h`, `math.h`, `limits.h`, `float.h`, `avx512f-mask-type.h`.
- Helper headers provide the shared lane containers, initialization data, compare helpers, and harness glue that this file assumes.

## Integration Points
- For run mode, the testsuite harness calls the file’s local test entry and treats any `abort()` or mismatched comparison as failure.

## Risks
- A passing run-time oracle does not guarantee the exact intended instruction was emitted, so semantic coverage can hide code-quality regressions.
- The test is optimization-sensitive, so valid canonicalization or combine changes can alter the expected code shape without a functional bug.
- Masked variants are common regression points for merge-versus-zero behavior, destination preservation, and correct mask-width handling.

## Test/Build Signals
- Mode directive: `dg-do run`.
- Build options: `dg-options "-O2 -mavx512vbmi"`.
- Effective-target prerequisites: `dg-require-effective-target avx512vbmi`.
- Run-mode success requires the harness-visible test entry to complete without `abort()` and with all computed/reference comparisons matching.
