# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/autovec.h

## Purpose
This file is a GCC testsuite header fixture named `autovec.h` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. It is meant to be included by sibling test drivers so shared typedefs, macros, or loop templates stay consistent across multiple target-specific wrappers. It exists to lock down shared autovectorization comparison macros and loop templates reused by sibling tests. The effective testcase surface is macro-generated through QUIET_EQ, QUIET_ORDERED, QUIET_UNEQ, SIGNALING_EQ, SIGNALING_GE, SIGNALING_GT, SIGNALING_LE, SIGNALING_LT, SIGNALING_LTGT, AUTOVEC, and 3 more.

## Important APIs/data structures
- Data-structure surface: typedefs v1ti, v1tf, vector-oriented type tokens v1ti, vector_size, v1tf.
- Preprocessor-generated API surface: QUIET_EQ, QUIET_ORDERED, QUIET_UNEQ, SIGNALING_EQ, SIGNALING_GE, SIGNALING_GT, SIGNALING_LE, SIGNALING_LT, SIGNALING_LTGT, AUTOVEC, and 3 more.
- Local macro definitions shaping the testcase: AUTOVEC_H, QUIET_EQ, QUIET_GE, QUIET_GT, QUIET_LE, QUIET_LT, QUIET_ORDERED, QUIET_UNEQ, QUIET_UNORDERED, SIGNALING_EQ, SIGNALING_GE, SIGNALING_GT, and 7 more.
- GCC attributes participating in semantics or code generation: vector_size.
- Builtins exercised directly by the testcase: __builtin_isgreaterequal, __builtin_isgreater, __builtin_islessequal, __builtin_isless, __builtin_isunordered.

## Control flow
- The header contributes shared declarations, typedefs, or loop templates; includers provide the actual harness action and target options.
- Raw source flow-shaping constructs include 1 `for` loop(s).

## Dependencies
- This helper header has no standalone harness action; target gating and execution requirements are inherited from whichever sibling tests include it.
- Local macro definitions that shape the testcase: AUTOVEC_H, QUIET_EQ, QUIET_GE, QUIET_GT, QUIET_LE, QUIET_LT, QUIET_ORDERED, QUIET_UNEQ, QUIET_UNORDERED, SIGNALING_EQ, SIGNALING_GE, SIGNALING_GT, SIGNALING_LE, SIGNALING_LT, and 5 more.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Builtins like __builtin_isgreaterequal, __builtin_isgreater, __builtin_islessequal, __builtin_isless, __builtin_isunordered form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through vector_size.
- As a shared header, its integration surface is primarily textual inclusion into many sibling wrappers rather than standalone compilation.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.
- As a shared header fixture, one edit can fan out into many sibling failures while the header itself provides no standalone signal.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, linking, or execution under the requested target options, with little extra post-processing.
