# Research: sources/gcc/gcc/testsuite/gcc.target/sh/attr-isr.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `attr-isr.c` under `sources/gcc/gcc/testsuite/gcc.target/sh`. DejaGNU drives it as a `compile target ! sh2a && nonpic` case, and the embedded directives define the observable success criteria for this SuperH backend scenario. It exists to lock down The call will clobber r0..r7, which will need not be saved/restored, but not the call-saved registers r8..r14. Check this by counting the register push insns.. The concrete callable surface in the file is __attribute. Scenario-shaping compiler options include -O.

## Important APIs/data structures
- Function definitions in the file: __attribute.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as rte, mov.l\tr\[0-7\],@-r15, mov.l\tr\[89\],@-r15, mov.l\tr1\[0-4\],@-r15, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are __attribute.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target ! sh2a && nonpic` with effective-target requirements none.
- In-source compiler-option dependencies: -O.
- The backend contract being exercised is primarily in the SuperH backend pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially rte, mov.l\tr\[0-7\],@-r15, mov.l\tr\[89\],@-r15, mov.l\tr1\[0-4\],@-r15, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit rte, mov.l\tr\[0-7\],@-r15, mov.l\tr\[89\],@-r15, mov.l\tr1\[0-4\],@-r15 while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target ! sh2a && nonpic`.
- In-source build options: -O.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "rte" 1} } */, /* { dg-final { scan-assembler-times "mov.l\tr\[0-7\],@-r15" 8 } } */, /* { dg-final { scan-assembler-not "mov.l\tr\[89\],@-r15" } } */, /* { dg-final { scan-assembler-not "mov.l\tr1\[0-4\],@-r15" } } */.
