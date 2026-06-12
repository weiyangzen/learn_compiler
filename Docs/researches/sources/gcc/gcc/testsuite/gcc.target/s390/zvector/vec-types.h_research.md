# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-types.h

## Purpose
This file is a GCC testsuite header fixture named `vec-types.h` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. It is meant to be included by sibling test drivers so shared typedefs, macros, or loop templates stay consistent across multiple target-specific wrappers. It exists to lock down shared vector typedefs and helper macros reused by neighboring vector tests. The effective testcase surface is macro-generated through GEN_SEQ_VEC.

## Important APIs/data structures
- Data-structure surface: typedefs v16qi, uv16qi, v8hi, uv8hi, v4si, uv4si, v2di, uv2di, v1ti, v2df, v1tf, v4sf, vector-oriented type tokens __vector, v16qi, uv16qi, v8hi, uv8hi, v4si, uv4si, v2di, uv2di, v1ti, v2df, v1tf, and 1 more.
- Preprocessor-generated API surface: GEN_SEQ_VEC.
- Local macro definitions shaping the testcase: VEC_TYPES_H, GEN_SEQ_VEC.
- Direct include dependencies that provide the effective API: <vecintrin.h>.
- GCC attributes participating in semantics or code generation: aligned.

## Control flow
- The header contributes shared declarations, typedefs, or loop templates; includers provide the actual harness action and target options.
- Raw source flow-shaping constructs include 1 `for` loop(s).

## Dependencies
- This helper header has no standalone harness action; target gating and execution requirements are inherited from whichever sibling tests include it.
- Source-level include dependencies: <vecintrin.h>.
- Local macro definitions that shape the testcase: VEC_TYPES_H, GEN_SEQ_VEC.
- Attribute parsing or optimization decisions depend on GCC honoring: aligned.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Attribute handling is part of the contract through aligned.
- As a shared header, its integration surface is primarily textual inclusion into many sibling wrappers rather than standalone compilation.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.
- As a shared header fixture, one edit can fan out into many sibling failures while the header itself provides no standalone signal.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, linking, or execution under the requested target options, with little extra post-processing.
