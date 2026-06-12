# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-reve-int-long.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-reve-int-long.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down Test that we use vpdi in order to reverse vectors with two elements instead of creating a literal-pool entry and permuting with vperm.. The concrete callable surface in the file is reved, revel, revef, revei. Scenario-shaping compiler options include -O2 -march=z14 -mzarch -mzvector -fno-unroll-loops.

## Important APIs/data structures
- Function definitions in the file: reved, revel, revef, revei.
- Direct include dependencies that provide the effective API: <vecintrin.h>.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 4 `return` site(s).
- Final validation is partly delegated to scan directives such as vpdi\t, verllg\t, vperm, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are reved, revel, revef, revei.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z14 -mzarch -mzvector -fno-unroll-loops.
- Source-level include dependencies: <vecintrin.h>.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vpdi\t, verllg\t, vperm, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vpdi\t, verllg\t, vperm while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O2 -march=z14 -mzarch -mzvector -fno-unroll-loops.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vpdi\t" 4 } } */, /* { dg-final { scan-assembler-times "verllg\t" 2 } } */, /* { dg-final { scan-assembler-times "vperm" 0 } } */.
