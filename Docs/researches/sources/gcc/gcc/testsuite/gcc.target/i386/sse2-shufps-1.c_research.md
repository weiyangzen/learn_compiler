# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-shufps-1.c

## Purpose
This run-mode intrinsic test exercises `_mm_shuffle_ps, _mm_set_ps` in `sse2-shufps-1.c` and checks that GCC's SSE2 support produces the right runtime result or code shape. Most of the file is structured as a narrow probe around one operation family so failures map back to a specific builtin lowering path.

## Important APIs/Data Structures
- Key functions: `select4`, `test`, `TEST`.
- SIMD/MMX intrinsics used directly: `_mm_shuffle_ps`, `_mm_set_ps`.
- Important target-facing types: `__m128`.
- Notable local/global data objects include `src`, `e`, which carry expected values, inputs, or dispatch tables for the check.
- Local preprocessor control points: `CHECK_H`, `TEST`, `MASK`.

## Control Flow
Runtime control flows through `select4`, `test`, `TEST`. The test sets up aligned vectors, scalar references, or volatile globals, invokes the target operation, then compares the observed result against a scalar expectation with `abort`-style failure paths.

## Dependencies
- Headers/includes: `emmintrin.h`.
- Primary codegen flags come from `dg-options`: `-O2 -msse2`.
- Execution/compilation is gated by effective-target requirements such as `sse2`.

## Integration Points
- It exercises GCC's x86 intrinsic headers directly, so changes in builtin declarations, header macros, or backend expansion can change behavior here.

## Risks
- The main risk is target specificity: these tests are intentionally narrow and can fail when backend lowering changes even if the surrounding C structure still looks correct.

## Test/Build Signals
- DejaGnu mode: `run`.
- Build flags: `-O2 -msse2`.
- Target gates: `sse2`.
- Runtime success depends on local `abort`/`__builtin_abort` checks or `check*` helpers reaching the end of execution without failure.
