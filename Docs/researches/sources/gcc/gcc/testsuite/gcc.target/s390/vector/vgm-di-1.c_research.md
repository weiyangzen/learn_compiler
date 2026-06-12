# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vgm-di-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vgm-di-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down Test loading constants which cannot be loaded via VECTOR GENERATE BYTE MASK nor via VECTOR REPLICATE IMMEDIATE but via VECTOR GENERATE MASK.. The concrete callable surface in the file is test_v1di_via_vgmb, test_v2di_via_vgmb, test_v1di_via_vgmb_wrap, test_v2di_via_vgmb_wrap, test_v1di_via_vgmh, test_v2di_via_vgmh, test_v1di_via_vgmf, test_v2di_via_vgmf, test_v1di_via_vgmg, test_v2di_via_vgmg. Scenario-shaping compiler options include -O2 -march=z13 -mzarch.

## Important APIs/data structures
- Function definitions in the file: test_v1di_via_vgmb, test_v2di_via_vgmb, test_v1di_via_vgmb_wrap, test_v2di_via_vgmb_wrap, test_v1di_via_vgmh, test_v2di_via_vgmh, test_v1di_via_vgmf, test_v2di_via_vgmf, test_v1di_via_vgmg, test_v2di_via_vgmg.
- Data-structure surface: typedefs v1di, v2di, vector-oriented type tokens v1di, vector_size, v2di.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 10 `return` site(s).
- Named entry points participating directly in this flow are test_v1di_via_vgmb, test_v2di_via_vgmb, test_v1di_via_vgmb_wrap, test_v2di_via_vgmb_wrap, test_v1di_via_vgmh, test_v2di_via_vgmh, test_v1di_via_vgmf, test_v2di_via_vgmf, test_v1di_via_vgmg, test_v2di_via_vgmg.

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
