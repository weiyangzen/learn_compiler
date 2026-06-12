# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-maskmovdqu.c

## Purpose
This run-mode intrinsic test exercises `_mm_loadu_si128, _mm_maskmoveu_si128` in `sse2-maskmovdqu.c` and checks that GCC's SSE2 support produces the right runtime result or code shape. Most of the file is structured as a narrow probe around one operation family so failures map back to a specific builtin lowering path.

## Important APIs/Data Structures
- Key functions: `TEST`.
- SIMD/MMX intrinsics used directly: `_mm_loadu_si128`, `_mm_maskmoveu_si128`.
- Important target-facing types: `__m128i`.
- Notable local/global data objects include `s`, `m`, `u`, which carry expected values, inputs, or dispatch tables for the check.
- Local preprocessor control points: `CHECK_H`, `TEST`, `MASK`, `mask_v`.

## Control Flow
Runtime control flows through `TEST`. The test sets up aligned vectors, scalar references, or volatile globals, invokes the target operation, then compares the observed result against a scalar expectation with `abort`-style failure paths. A loop over prepared inputs or a dispatch table amplifies coverage.

## Dependencies
- Headers/includes: `emmintrin.h`.
- Primary codegen flags come from `dg-options`: `-O2 -msse2`.
- Execution/compilation is gated by effective-target requirements such as `sse2`.

## Integration Points
- It exercises GCC's x86 intrinsic headers directly, so changes in builtin declarations, header macros, or backend expansion can change behavior here.

## Risks
- The source uses explicit casts or aliasing-sensitive memory views, so backend or optimizer changes around type punning can affect the test independently of the target instruction being checked.
- Several operations depend on alignment or exact load/store forms, so target-independent cleanup that rewrites memory access strategy could change the observed instruction mix or runtime safety.

## Test/Build Signals
- DejaGnu mode: `run`.
- Build flags: `-O2 -msse2`.
- Target gates: `sse2`.
- Runtime success depends on local `abort`/`__builtin_abort` checks or `check*` helpers reaching the end of execution without failure.
