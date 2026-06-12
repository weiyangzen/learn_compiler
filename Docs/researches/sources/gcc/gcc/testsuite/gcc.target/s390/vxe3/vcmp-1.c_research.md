# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vxe3/vcmp-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vcmp-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vxe3`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 Vector Enhancements Facility 3 scenario. It exists to lock down ** cmpeq: ** vceqq %v24,%v24,%v26 ** br %r14. The concrete callable surface in the file is cmpeq, cmpgt, cmpgtu.

## Important APIs/data structures
- Function definitions in the file: cmpeq, cmpgt, cmpgtu.
- Data-structure surface: typedefs V1TI, UV1TI, vector-oriented type tokens vector_size.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 3 `return` site(s).
- Named entry points participating directly in this flow are cmpeq, cmpgt, cmpgtu.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements int128.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 Vector Enhancements Facility 3 pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Attribute handling is part of the contract through vector_size.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- Effective-target gating: int128.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" "" } } */.
