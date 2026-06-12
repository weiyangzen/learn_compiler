# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-load_bndry-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-load_bndry-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down S/390 zVector coverage for the `vec-load_bndry-1` scenario. The concrete callable surface in the file is foo64, foo128, foo256, foo512, foo1024, foo2048, foo4096. Scenario-shaping compiler options include -O0 -mzarch -march=z13 -mzvector.

## Important APIs/data structures
- Function definitions in the file: foo64, foo128, foo256, foo512, foo1024, foo2048, foo4096.
- Direct include dependencies that provide the effective API: <vecintrin.h>.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 7 `return` site(s).
- Final validation is partly delegated to scan directives such as \tvlbb\t%v..?,0\\(%r..?\\),0, \tvlbb\t%v..?,0\\(%r..?\\),1, \tvlbb\t%v..?,0\\(%r..?\\),2, \tvlbb\t%v..?,0\\(%r..?\\),3, \tvlbb\t%v..?,0\\(%r..?\\),4, \tvlbb\t%v..?,0\\(%r..?\\),5, and 1 more, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo64, foo128, foo256, foo512, foo1024, foo2048, foo4096.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O0 -mzarch -march=z13 -mzvector.
- Source-level include dependencies: <vecintrin.h>.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \tvlbb\t%v..?,0\\(%r..?\\),0, \tvlbb\t%v..?,0\\(%r..?\\),1, \tvlbb\t%v..?,0\\(%r..?\\),2, \tvlbb\t%v..?,0\\(%r..?\\),3, \tvlbb\t%v..?,0\\(%r..?\\),4, \tvlbb\t%v..?,0\\(%r..?\\),5, \tvlbb\t%v..?,0\\(%r..?\\),6, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \tvlbb\t%v..?,0\\(%r..?\\),0, \tvlbb\t%v..?,0\\(%r..?\\),1, \tvlbb\t%v..?,0\\(%r..?\\),2, \tvlbb\t%v..?,0\\(%r..?\\),3, and 3 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O0 -mzarch -march=z13 -mzvector.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "\tvlbb\t%v..?,0\\(%r..?\\),0" 1 } } */, /* { dg-final { scan-assembler-times "\tvlbb\t%v..?,0\\(%r..?\\),1" 2 } } */, /* { dg-final { scan-assembler-times "\tvlbb\t%v..?,0\\(%r..?\\),2" 3 } } */, /* { dg-final { scan-assembler-times "\tvlbb\t%v..?,0\\(%r..?\\),3" 4 } } */, /* { dg-final { scan-assembler-times "\tvlbb\t%v..?,0\\(%r..?\\),4" 5 } } */, /* { dg-final { scan-assembler-times "\tvlbb\t%v..?,0\\(%r..?\\),5" 6 } } */, and 1 more.
