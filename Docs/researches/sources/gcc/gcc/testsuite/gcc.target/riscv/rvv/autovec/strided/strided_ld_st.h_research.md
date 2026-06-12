# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/strided/strided_ld_st.h

## Purpose
This header is the shared generator for the strided load/store subset. It defines the typed loop body that the compile tests vectorize and the run tests call.

## Important APIs/Data Structures
The key macros are `DEF_STRIDED_LD_ST_FORM_1`, `DEF_STRIDED_LD_ST_FORM_1_WRAP`, `RUN_STRIDED_LD_ST_FORM_1`, and `RUN_STRIDED_LD_ST_FORM_1_WRAP`. The generated symbol shape is `vec_strided_load_store_<T>_form_1` and its signature is `(T *restrict out, T *restrict in, long stride, size_t size)`.

## Control Flow
The generated function is a single counted loop over `i` that copies `in[i * stride]` to `out[i * stride]`. There is no masking in source; the RVV tests rely on the vectorizer to turn this sparse access pattern into masked-length strided memory operations.

## Dependencies
It depends only on standard GCC test headers `stdint-gcc.h`, `stdbool.h`, and `stddef.h`. Local integration is through the run and compile wrappers in the same `strided/` directory.

## Integration Points
Every `strided_ld_st-1-*.c` file includes this header to instantiate one typed loop, and every `strided_ld_st-run-1-*.c` wrapper binds it to shared datasets and the shared `main` in `strided_ld_st_run.h`.

## Risks
Because the logic is macro-generated, a change here fan-outs across all typed tests at once. The generated loop is intentionally minimal, so most failures come from compiler transformation differences rather than source complexity.

## Test/Build Signals
The header itself has no DejaGNU directives, but downstream files built from it check RVV strided ops such as `vlse*` and `vsse*` plus optimized-tree markers like `MASK_LEN_STRIDED_LOAD` and `MASK_LEN_STRIDED_STORE`.
