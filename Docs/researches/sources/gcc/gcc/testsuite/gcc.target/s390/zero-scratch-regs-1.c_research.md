# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zero-scratch-regs-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `zero-scratch-regs-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this target-specific backend scenario. It exists to lock down Ensure that all call clobbered GPRs, FPRs, and VRs are zeroed and all call saved registers are kept.. The concrete callable surface in the file is foo. Scenario-shaping compiler options include -O2 -fzero-call-used-regs=all -march=z13 -mzarch.

## Important APIs/data structures
- Function definitions in the file: foo.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as lghi\t, lghi\t%r0,0, lghi\t%r1,0, lghi\t%r2,0, lghi\t%r3,0, lghi\t%r4,0, and 34 more, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -fzero-call-used-regs=all -march=z13 -mzarch.
- The backend contract being exercised is primarily in the target-specific backend pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially lghi\t, lghi\t%r0,0, lghi\t%r1,0, lghi\t%r2,0, lghi\t%r3,0, lghi\t%r4,0, lghi\t%r5,0, vzero\t, and 32 more, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit lghi\t, lghi\t%r0,0, lghi\t%r1,0, lghi\t%r2,0, and 36 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -fzero-call-used-regs=all -march=z13 -mzarch.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "lghi\t" 6 } } */, /* { dg-final { scan-assembler "lghi\t%r0,0" } } */, /* { dg-final { scan-assembler "lghi\t%r1,0" } } */, /* { dg-final { scan-assembler "lghi\t%r2,0" } } */, /* { dg-final { scan-assembler "lghi\t%r3,0" } } */, /* { dg-final { scan-assembler "lghi\t%r4,0" } } */, and 35 more.
