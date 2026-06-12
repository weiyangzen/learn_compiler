# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc/vls-cc-common.h

## Purpose
This file is a GCC testsuite header fixture named `vls-cc-common.h` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc`. It is designed to be included by sibling wrappers so one semantic scenario can be recompiled under several ABI and XLEN combinations. It exists to lock down shared fixed-length vector typedefs, fixture structs, and the `riscv_vls_cc` attribute macro. The testcase surface is mostly macro-generated through VLS_CC, INIT_INT32X4, INIT_FLOAT32X4, INIT_INT16X8, INIT_INT32X3, INIT_FLOAT32X3, VEC_SIZE_BYTES, VEC_ELEMENT_COUNT.

## Important APIs/data structures
- Callable declarations or macro-generated entry points visible in source: riscv_vls_cc.
- Data-structure surface: typedefs vector_size, vec1, vec, vec_array, int32x4_t, struct_single_vector_t.
- Preprocessor-generated API surface: VLS_CC, INIT_INT32X4, INIT_FLOAT32X4, INIT_INT16X8, INIT_INT32X3, INIT_FLOAT32X3, VEC_SIZE_BYTES, VEC_ELEMENT_COUNT.
- Local macro definitions shaping the testcase: VLS_CC_COMMON_H, ABI_VLEN, VLS_CC, INIT_INT32X4, INIT_FLOAT32X4, INIT_INT16X8, INIT_INT32X3, INIT_FLOAT32X3, VEC_SIZE_BYTES, VEC_ELEMENT_COUNT.
- Direct include dependencies that provide the effective API: <stdint-gcc.h>.
- GCC attributes participating in semantics or optimization: riscv_vls_cc, ABI_VLEN, vector_size, N.
- This header also defines the reusable vector typedef family, small fixture structs/unions, function-pointer types, and initializer/helper macros that all `vls-cc` scenario headers build on.

## Control flow
- The header contributes the shared function body or type fixture; includers supply the ABI choice and the concrete scan expectations.

## Dependencies
- This helper header has no standalone harness action; target gating and execution requirements are inherited from includers.
- Source-level include dependencies: <stdint-gcc.h>.
- Local macro definitions that shape the testcase: VLS_CC_COMMON_H, ABI_VLEN, VLS_CC, INIT_INT32X4, INIT_FLOAT32X4, INIT_INT16X8, INIT_INT32X3, INIT_FLOAT32X3, VEC_SIZE_BYTES, VEC_ELEMENT_COUNT.
- Attribute parsing or optimization decisions depend on GCC honoring: riscv_vls_cc, ABI_VLEN, vector_size, N.
- The test family depends on GCC's `riscv_vls_cc` attribute implementation, fixed-length vector extension semantics, and target triples that match the chosen ABI_VLEN and XLEN combination.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Attribute handling is part of the contract through riscv_vls_cc, ABI_VLEN, vector_size, N.
- As a shared header, its integration surface is primarily textual inclusion into many sibling test wrappers.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can stay invisible if the emitted pattern still matches.
- As a shared header fixture, one edit can fan out into many sibling failures while the header itself provides no standalone signal.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, linking, or execution under the requested RVV options, with little extra post-processing.
