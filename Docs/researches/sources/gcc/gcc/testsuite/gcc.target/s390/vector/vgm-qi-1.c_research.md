# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vgm-qi-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vgm-qi-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down Test loading constants which cannot be loaded via VECTOR GENERATE BYTE MASK nor via VECTOR REPLICATE IMMEDIATE but via VECTOR GENERATE MASK.. The concrete callable surface in the file is test_v1qi_via_vgmb, test_v2qi_via_vgmb, test_v4qi_via_vgmb, test_v8qi_via_vgmb, test_v16qi_via_vgmb, test_v1qi_via_vgmb_wrap, test_v2qi_via_vgmb_wrap, test_v4qi_via_vgmb_wrap, test_v8qi_via_vgmb_wrap, test_v16qi_via_vgmb_wrap, test_v2qi_via_vgmh, test_v4qi_via_vgmh, and 7 more. Scenario-shaping compiler options include -O2 -march=z13 -mzarch.

## Important APIs/data structures
- Function definitions in the file: test_v1qi_via_vgmb, test_v2qi_via_vgmb, test_v4qi_via_vgmb, test_v8qi_via_vgmb, test_v16qi_via_vgmb, test_v1qi_via_vgmb_wrap, test_v2qi_via_vgmb_wrap, test_v4qi_via_vgmb_wrap, test_v8qi_via_vgmb_wrap, test_v16qi_via_vgmb_wrap, test_v2qi_via_vgmh, test_v4qi_via_vgmh, test_v8qi_via_vgmh, test_v16qi_via_vgmh, test_v4qi_via_vgmf, test_v8qi_via_vgmf, and 3 more.
- Data-structure surface: typedefs v1qi, v2qi, v4qi, v8qi, v16qi, vector-oriented type tokens v1qi, vector_size, v2qi, v4qi, v8qi, v16qi.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 19 `return` site(s).
- Named entry points participating directly in this flow are test_v1qi_via_vgmb, test_v2qi_via_vgmb, test_v4qi_via_vgmb, test_v8qi_via_vgmb, test_v16qi_via_vgmb, test_v1qi_via_vgmb_wrap, test_v2qi_via_vgmb_wrap, test_v4qi_via_vgmb_wrap, test_v8qi_via_vgmb_wrap, test_v16qi_via_vgmb_wrap, test_v2qi_via_vgmh, test_v4qi_via_vgmh, and 7 more.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements s390_vx.
- In-source compiler-option dependencies: -O2 -march=z13 -mzarch.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Attribute handling is part of the contract through vector_size.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=z13 -mzarch.
- Effective-target gating: s390_vx.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" "" } } */.
