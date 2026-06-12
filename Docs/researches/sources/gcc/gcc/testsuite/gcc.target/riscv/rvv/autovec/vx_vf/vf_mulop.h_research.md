# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vf_mulop.h

## Purpose
This header is the macro template library for floating vector-scalar multiply-family tests. It generates simple multiply-add/subtract forms, accumulator-oriented variants, widened variants, and manually unrolled loop bodies that the GCC RVV autovectorizer is expected to recognize.

## Important APIs/data structures
The main API surface is the set of `DEF_*` and `RUN_*` macros: `DEF_VF_MULOP_CASE_0`, `DEF_VF_MULOP_ACC_CASE_0`, `DEF_VF_MULOP_WIDEN_CASE_0`, their `_WRAP` and `RUN_` aliases, plus case-1 generators backed by `VF_MULOP_BODY_X4` through `VF_MULOP_BODY_X128` and the corresponding accumulator bodies up to `VF_MULOP_ACC_BODY_X256`. The generated functions operate over caller-owned arrays such as `out`, `in`, and, in widened forms, a narrow scalar array `f`.

## Control flow
Case-0 macros emit straight loops like `out[i] = NEG (f * out[i] OP in[i])` or `out[i] = NEG ((T2) *f * (T2) in[i] OP out[i])`. Case-1 macros emit `while (k < n)` loops that repeatedly mutate a temporary scalar and expand a chosen unrolled body, which is how the tests vary code shape without hand-writing many near-duplicate functions. The accumulator helper also returns `in[i - 1]` in one variant specifically to keep the multiplicand live and bias code generation toward fused accumulate patterns.

## Dependencies
This header includes only `stdint.h`, but it is tightly coupled to downstream run harnesses and data headers that define `T`, `T1`, `T2`, `NAME`, `OP`, `NEG`, `TEST_RUN`, and sometimes `TEST_OUT`. Widened forms additionally assume the caller passes a pointer `f` rather than a scalar so the dereference syntax `*f` is valid.

## Integration points
Files like `vf_vfmacc-run-1-f32.c`, `vf_vfnmsub-run-1-f64.c`, and `vf_vfwnmacc-run-1-f16.c` use this header as their code generator. In practice it is the functional template layer that sits between tiny driver files and the shared execution harnesses `vf_mulop_run.h` or `vf_mulop_widen_run.h`.

## Risks
The generated expressions are macro-heavy and sensitive to caller conventions, especially around `NEG` signs and whether `out` is the accumulator or the multiplicand sink. The accumulator case-1 body intentionally reuses `out[k + 1]` across both lanes, which is a shape-driving choice that can be surprising if read as a normal numerical kernel rather than as a vectorization test scaffold.

## Test/build signals
This header has no standalone `dg-*` directives. Its correctness signal comes from the downstream run tests that instantiate these macros and then validate numerical results against `vf_mulop_data.h` or exact widened scalar references.
