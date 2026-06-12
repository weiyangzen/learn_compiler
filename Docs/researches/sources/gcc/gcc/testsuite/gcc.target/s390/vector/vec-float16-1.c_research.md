# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-float16-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vec-float16-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile target float16` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down ABI tests. Arguments and return value are passed via vector registers for vector sizes less than or equal to 16 bytes. Larger vectors or more than 8 vectors are passed via reference.. The concrete callable surface in the file is T. Scenario-shaping compiler options include -O2.

## Important APIs/data structures
- Function definitions in the file: T.
- Data-structure surface: typedefs v1hf, v2hf, v4hf, v8hf, v16hf, vector-oriented type tokens vector_size, v1hf, v2hf, v4hf, v8hf, v16hf, v16hf_callee_arg_2.
- Preprocessor-generated API surface: T(v1hf), T(v2hf), T(v4hf), T(v8hf).
- Local macro definitions shaping the testcase: ZERO_v1hf, ZERO_v2hf, ZERO_v4hf, ZERO_v8hf, T.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- Most effective control flow comes from macro expansion, keeping the wrapper small while steering the compiler into one target-specific lowering path.
- Raw source flow-shaping constructs include 10 `return` site(s).
- Named entry points participating directly in this flow are T.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target float16` with effective-target requirements s390_mvx.
- In-source compiler-option dependencies: -O2.
- Local macro definitions that shape the testcase: ZERO_v1hf, ZERO_v2hf, ZERO_v4hf, ZERO_v8hf, T.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Attribute handling is part of the contract through vector_size.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target float16`.
- In-source build options: -O2.
- Effective-target gating: s390_mvx.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" "" } } */.
