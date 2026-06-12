# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vxe3/veval-4.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `veval-4.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vxe3`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 Vector Enhancements Facility 3 scenario. It exists to lock down S/390 Vector Enhancements Facility 3 coverage for the `veval-4` scenario. The concrete callable surface in the file is ior_ior.

## Important APIs/data structures
- Function definitions in the file: ior_ior.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `for` loop(s).
- Final validation is partly delegated to scan directives such as \tveval\t%v[0-9]+,%v[0-9]+,%v[0-9]+,%v[0-9]+,127, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are ior_ior.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- The backend contract being exercised is primarily in the S/390 Vector Enhancements Facility 3 pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \tveval\t%v[0-9]+,%v[0-9]+,%v[0-9]+,%v[0-9]+,127, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \tveval\t%v[0-9]+,%v[0-9]+,%v[0-9]+,%v[0-9]+,127 while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {\tveval\t%v[0-9]+,%v[0-9]+,%v[0-9]+,%v[0-9]+,127} 8 } } */.
