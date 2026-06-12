# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial/s390-vec-length-3.h

## Purpose
This file is a GCC s390 testsuite header fixture named `s390-vec-length-3.h` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial`. It is meant to be included by sibling wrappers so one shared fixture can be rebuilt under several vectorization or ABI modes. It exists to lock down macro-generated loop bodies for vector load/store-with-length partial-vectorization scenarios. The effective test surface is largely macro-generated through test.

## Important APIs/data structures
- Preprocessor-generated API surface: test.
- Local macro definitions shaping semantics: N_uint8_t, N_int8_t, N_uint16_t, N_int16_t, N_uint32_t, N_int32_t, N_float, N_uint64_t, N_int64_t, N_double, test.
- Direct include dependencies: "s390-vec-length.h".
- GCC attributes used as part of the contract: noinline, noclone.

## Control flow
- The header contributes shared declarations, loops, or helper macros; includers supply the actual harness mode and scan expectations.
- Raw source flow-shaping constructs include 1 `for` loop(s).

## Dependencies
- This helper header has no standalone harness mode; target gating and runtime requirements are inherited from includers.
- Source-level include dependencies: "s390-vec-length.h".
- Local macro definitions that shape the testcase: N_uint8_t, N_int8_t, N_uint16_t, N_int16_t, N_uint32_t, N_int32_t, N_float, N_uint64_t, N_int64_t, N_double, test.
- Attribute and ABI-sensitive behavior depends on GCC honoring: noinline, noclone.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Neighboring fixture headers or sibling source inclusions provide shared scaffolding via "s390-vec-length.h".
- Attribute handling is part of the integration surface through noinline, noclone.
- As a shared header, its integration surface is primarily textual inclusion into multiple wrappers that vary optimization or vector-length settings.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.
- As a shared header fixture, one edit can fan out into many sibling failures while the header itself provides no standalone signal.
- Exact `vll`/`vstl` counts are sensitive to vectorizer heuristics and cleanup passes, which makes the tests valuable regressors but also somewhat brittle across intentional tuning.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
