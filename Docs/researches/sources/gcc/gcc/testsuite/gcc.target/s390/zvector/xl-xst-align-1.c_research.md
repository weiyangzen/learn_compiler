# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/xl-xst-align-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `xl-xst-align-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down Make sure no alignment hints are generated.. The concrete callable surface in the file is foo, bar, baz, foo2, bar2, baz2. Scenario-shaping compiler options include -O3 -mzarch -march=z14 -mzvector.

## Important APIs/data structures
- Function definitions in the file: foo, bar, baz, foo2, bar2, baz2.
- Direct include dependencies that provide the effective API: <vecintrin.h>.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 4 `return` site(s).
- Final validation is partly delegated to scan directives such as vl.*,3, vst.*,3, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo, bar, baz, foo2, bar2, baz2.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z14 -mzvector.
- Source-level include dependencies: <vecintrin.h>.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vl.*,3, vst.*,3, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vl.*,3, vst.*,3 while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O3 -mzarch -march=z14 -mzvector.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "vl.*,3" } } */, /* { dg-final { scan-assembler-not "vst.*,3" } } */.
