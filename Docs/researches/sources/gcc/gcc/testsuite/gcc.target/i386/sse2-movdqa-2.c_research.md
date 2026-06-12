# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-movdqa-2.c

## Purpose
This run-mode intrinsic test exercises `_mm_store_si128, _mm_set_epi32` in `sse2-movdqa-2.c` and checks that GCC's SSE2 support produces the right runtime result or code shape. Most of the file is structured as a narrow probe around one operation family so failures map back to a specific builtin lowering path.

## Important APIs/Data Structures
- Key functions: `test`, `TEST`, `aligned`.
- SIMD/MMX intrinsics used directly: `_mm_store_si128`, `_mm_set_epi32`.
- Important target-facing types: `__m128i`.
- Notable local/global data objects include `e`, which carry expected values, inputs, or dispatch tables for the check.
- Local preprocessor control points: `CHECK_H`, `TEST`.

## Control Flow
Runtime control flows through `test`, `TEST`, `aligned`. The test sets up aligned vectors, scalar references, or volatile globals, invokes the target operation, then compares the observed result against a scalar expectation with `abort`-style failure paths.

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
