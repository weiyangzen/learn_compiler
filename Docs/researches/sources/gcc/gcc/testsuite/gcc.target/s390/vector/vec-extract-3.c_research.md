# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-extract-3.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vec-extract-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile target lp64` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down ** extractnthuchar: ** vlgvb %r2,%v24,3\(%r2\) ** br %r14. The concrete callable surface in the file is extractnthuchar, extractnthchar, extractnthushort, extractnthshort, extractnthuint, extractnthint, extractnthulong, extractnthlong, extractnthfloat, extractnthdouble, extractnthuintm1displacement. Scenario-shaping compiler options include -O2 -march=z13 -mzarch.

## Important APIs/data structures
- Function definitions in the file: extractnthuchar, extractnthchar, extractnthushort, extractnthshort, extractnthuint, extractnthint, extractnthulong, extractnthlong, extractnthfloat, extractnthdouble, extractnthuintm1displacement.
- Data-structure surface: typedefs uv16qi, v16qi, uv8hi, v8hi, uv4si, v4si, uv2di, v2di, v4sf, v2df, vector-oriented type tokens uv16qi, vector_size, v16qi, uv8hi, v8hi, uv4si, v4si, uv2di, v2di, v4sf, v2df.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 11 `return` site(s).
- Named entry points participating directly in this flow are extractnthuchar, extractnthchar, extractnthushort, extractnthshort, extractnthuint, extractnthint, extractnthulong, extractnthlong, extractnthfloat, extractnthdouble, extractnthuintm1displacement.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target lp64` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z13 -mzarch.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Attribute handling is part of the contract through vector_size.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target lp64`.
- In-source build options: -O2 -march=z13 -mzarch.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" } } */.
