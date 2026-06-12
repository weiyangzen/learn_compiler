# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-extract-4.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vec-extract-4.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile target float16` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down *********** * REGISTER * ***********. The concrete callable surface in the file is vec_extract_first_v1hf, vec_extract_first_v2hf, vec_extract_first_v4hf, vec_extract_first_v8hf, vec_extract_second_v2hf, vec_extract_second_v4hf, vec_extract_second_v8hf, vec_extract_third_v4hf, vec_extract_third_v8hf, vec_extract_fourth_v4hf, vec_extract_fourth_v8hf, vec_extract_fifth_v8hf, and 26 more. Scenario-shaping compiler options include -O2.

## Important APIs/data structures
- Function definitions in the file: vec_extract_first_v1hf, vec_extract_first_v2hf, vec_extract_first_v4hf, vec_extract_first_v8hf, vec_extract_second_v2hf, vec_extract_second_v4hf, vec_extract_second_v8hf, vec_extract_third_v4hf, vec_extract_third_v8hf, vec_extract_fourth_v4hf, vec_extract_fourth_v8hf, vec_extract_fifth_v8hf, vec_extract_sixth_v8hf, vec_extract_seventh_v8hf, vec_extract_eighth_v8hf, vec_extract_nth_plus_v1hf, and 22 more.
- Data-structure surface: typedefs v1hf, v2hf, v4hf, v8hf, vector-oriented type tokens vector_size, v1hf, v2hf, v4hf, v8hf.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 19 `return` site(s).
- Named entry points participating directly in this flow are vec_extract_first_v1hf, vec_extract_first_v2hf, vec_extract_first_v4hf, vec_extract_first_v8hf, vec_extract_second_v2hf, vec_extract_second_v4hf, vec_extract_second_v8hf, vec_extract_third_v4hf, vec_extract_third_v8hf, vec_extract_fourth_v4hf, vec_extract_fourth_v8hf, vec_extract_fifth_v8hf, and 26 more.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target float16` with effective-target requirements s390_mvx.
- In-source compiler-option dependencies: -O2.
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
