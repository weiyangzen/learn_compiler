# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vxe3/vrl-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vrl-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vxe3`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 Vector Enhancements Facility 3 scenario. It exists to lock down S/390 Vector Enhancements Facility 3 coverage for the `vrl-1` scenario. The concrete callable surface in the file is vrlf, vrlg, vrlq.

## Important APIs/data structures
- Function definitions in the file: vrlf, vrlg, vrlq.
- Data-structure surface: typedefs UV4SI, UV2DI, UV1TI, vector-oriented type tokens vector_size.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 3 `return` site(s).
- Final validation is partly delegated to scan directives such as \tvrlf\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0, \tvrlg\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0, \tvrlq\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are vrlf, vrlg, vrlq.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements int128.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 Vector Enhancements Facility 3 pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \tvrlf\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0, \tvrlg\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0, \tvrlq\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \tvrlf\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0, \tvrlg\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0, \tvrlq\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0 while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- Effective-target gating: int128.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\tvrlf\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0} } } */, /* { dg-final { scan-assembler {\tvrlg\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0} } } */, /* { dg-final { scan-assembler {\tvrlq\t%v[0-9]+,%v[0-9]+,%v[0-9]+,0} } } */.
