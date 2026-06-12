# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-set-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vec-set-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down ** setdf0: ** vpdi %v24,%v0,%v24,1 ** br %r14. The concrete callable surface in the file is setdf0, setdf1, setdfn, set1df, set1dfn, setsf0, setsf1, setsf2, setsf3, setsfn. Scenario-shaping compiler options include -O2 -march=arch11 -mzarch.

## Important APIs/data structures
- Function definitions in the file: setdf0, setdf1, setdfn, set1df, set1dfn, setsf0, setsf1, setsf2, setsf3, setsfn.
- Data-structure surface: typedefs V2DF, V1DF, V4SF, vector-oriented type tokens vector_size.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 10 `return` site(s).
- Named entry points participating directly in this flow are setdf0, setdf1, setdfn, set1df, set1dfn, setsf0, setsf1, setsf2, setsf3, setsfn.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=arch11 -mzarch.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Attribute handling is part of the contract through vector_size.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=arch11 -mzarch.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" } } */.
