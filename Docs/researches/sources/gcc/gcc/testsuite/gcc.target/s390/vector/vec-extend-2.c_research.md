# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-extend-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vec-extend-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down ** extendv4qiv4hi2: ** vuphb %v24,%v24 ** br %r14. The concrete callable surface in the file is extendv4qiv4hi2, extendv4hiv4si2, extenduv4qiuv4hi2, extenduv4hiuv4si2. Scenario-shaping compiler options include -O2 -march=z13 -mzarch.

## Important APIs/data structures
- Function definitions in the file: extendv4qiv4hi2, extendv4hiv4si2, extenduv4qiuv4hi2, extenduv4hiuv4si2.
- Data-structure surface: typedefs v4qi, v4hi, v4si, uv4qi, uv4hi, uv4si, vector-oriented type tokens v4qi, vector_size, v4hi, v4si, uv4qi, uv4hi, uv4si.
- GCC attributes participating in semantics or code generation: vector_size.
- Builtins exercised directly by the testcase: __builtin_convertvector.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 4 `return` site(s).
- Named entry points participating directly in this flow are extendv4qiv4hi2, extendv4hiv4si2, extenduv4qiuv4hi2, extenduv4hiuv4si2.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z13 -mzarch.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Builtins like __builtin_convertvector form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through vector_size.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=z13 -mzarch.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" "" } } */.
