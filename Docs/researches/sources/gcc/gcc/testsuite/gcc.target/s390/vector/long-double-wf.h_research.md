# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-wf.h

## Purpose
This file is a GCC s390 testsuite header fixture named `long-double-wf.h` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. It is meant to be included by sibling wrappers so one shared fixture can be rebuilt under several vectorization or ABI modes. It exists to lock down macro-generated stress kernels for z14 long-double arithmetic, compare, and fused-operation instruction selection. The effective test surface is largely macro-generated through ADD, DIV, FABSL, ISINFL, MUL, MUL_ADD, MUL_SUB, NEG, and 13 more.

## Important APIs/data structures
- Preprocessor-generated API surface: ADD, DIV, FABSL, ISINFL, MUL, MUL_ADD, MUL_SUB, NEG, NEG_MUL_ADD, NEG_MUL_SUB, and 11 more.
- Local macro definitions shaping semantics: LONG_DOUBLE_WF_H, ADD, DIV, FABSL, ISINFL, MUL, MUL_ADD, MUL_SUB, NEG, NEG_MUL_ADD, NEG_MUL_SUB, QUIET_IFEQUAL, QUIET_IFGREATER, QUIET_IFLESS, and 8 more.
- Direct include dependencies: <math.h>.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_isgreater, __builtin_isless, __builtin_isunordered.

## Control flow
- The header contributes shared declarations, loops, or helper macros; includers supply the actual harness mode and scan expectations.
- Raw source flow-shaping constructs include 1 `while` loop(s), 1 `return` site(s).

## Dependencies
- This helper header has no standalone harness mode; target gating and runtime requirements are inherited from includers.
- Source-level include dependencies: <math.h>.
- Local macro definitions that shape the testcase: LONG_DOUBLE_WF_H, ADD, DIV, FABSL, ISINFL, MUL, MUL_ADD, MUL_SUB, NEG, NEG_MUL_ADD, NEG_MUL_SUB, QUIET_IFEQUAL, QUIET_IFGREATER, QUIET_IFLESS, and 8 more.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Builtins like __builtin_isgreater, __builtin_isless, __builtin_isunordered connect the testcase to GCC front-end expansion rules and to hard failure reporting.
- As a shared header, its integration surface is primarily textual inclusion into multiple wrappers that vary optimization or vector-length settings.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.
- As a shared header fixture, one edit can fan out into many sibling failures while the header itself provides no standalone signal.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
