# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-mmx.c

## Purpose
This run-mode intrinsic test exercises `_mm_setzero_si64, _mm_cmpeq_pi8, _mm_sub_si64, _mm_add_si64, _mm_and_si64` in `sse2-mmx.c` and checks that GCC's SSE2 support produces the right runtime result or code shape. Most of the file is structured as a narrow probe around one operation family so failures map back to a specific builtin lowering path.

## Important APIs/Data Structures
- Key functions: `unsigned_add3`, `sse2_test`.
- SIMD/MMX intrinsics used directly: `_mm_setzero_si64`, `_mm_cmpeq_pi8`, `_mm_sub_si64`, `_mm_add_si64`, `_mm_and_si64`, `_mm_xor_si64`, `_mm_or_si64`, `_mm_srli_si64`, `_mm_empty`.
- Important target-facing types: `__m64`.
- Notable local/global data objects include `a`, `b`, `result`, `check`, which carry expected values, inputs, or dispatch tables for the check.
- Local preprocessor control points: `N`.

## Control Flow
Runtime control flows through `unsigned_add3`, `sse2_test`. The test sets up aligned vectors, scalar references, or volatile globals, invokes the target operation, then compares the observed result against a scalar expectation with `abort`-style failure paths. A loop over prepared inputs or a dispatch table amplifies coverage.

## Dependencies
- Headers/includes: `sse2-check.h`, `mmintrin.h`.
- Primary codegen flags come from `dg-options`: `-O2 -msse2`.
- Execution/compilation is gated by effective-target requirements such as `sse2`.

## Integration Points
- It plugs into the `sse2-check.h` harness, which supplies the canonical SSE2 test entry convention and result-check helpers used across this testsuite directory.
- It exercises GCC's x86 intrinsic headers directly, so changes in builtin declarations, header macros, or backend expansion can change behavior here.

## Risks
- The source uses explicit casts or aliasing-sensitive memory views, so backend or optimizer changes around type punning can affect the test independently of the target instruction being checked.
- MMX/SSE interaction is a recurring edge here; missing state cleanup or different register allocation around MMX builtins can produce non-obvious failures.

## Test/Build Signals
- DejaGnu mode: `run`.
- Build flags: `-O2 -msse2`.
- Target gates: `sse2`.
- Runtime success depends on local `abort`/`__builtin_abort` checks or `check*` helpers reaching the end of execution without failure.
