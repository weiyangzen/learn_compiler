# Research: sources/gcc/gcc/testsuite/gcc.target/sh/attr-isr-nosave_low_regs.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `attr-isr-nosave_low_regs.c` under `sources/gcc/gcc/testsuite/gcc.target/sh`. DejaGNU drives it as a `compile target banked_r0r7_isr && nonpic` case, and the embedded directives define the observable success criteria for this SuperH backend scenario. It exists to lock down A call will clobber all call-saved registers. If #pragma nosave_low_regs is specified, do not save/restore r0..r7. (On SH3* and SH4* r0..r7 are banked) Call-saved registers r8..r13 also don't need to be restored. To test that we look for register push insns such as 'mov.l r0,@-r15'.. The concrete callable surface in the file is foo, delay. Scenario-shaping compiler options include -O.

## Important APIs/data structures
- Function definitions in the file: foo, delay.
- GCC attributes participating in semantics or code generation: nosave_low_regs.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as rte, mov.l\tr\[0-9\],@-r15, mov.l\tr1\[0-4\],@-r15, macl, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo, delay.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target banked_r0r7_isr && nonpic` with effective-target requirements none.
- In-source compiler-option dependencies: -O.
- Attribute parsing or optimization decisions depend on GCC honoring: nosave_low_regs.
- The backend contract being exercised is primarily in the SuperH backend pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially rte, mov.l\tr\[0-9\],@-r15, mov.l\tr1\[0-4\],@-r15, macl, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through nosave_low_regs.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit rte, mov.l\tr\[0-9\],@-r15, mov.l\tr1\[0-4\],@-r15, macl while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target banked_r0r7_isr && nonpic`.
- In-source build options: -O.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "rte" 1 } } */, /* { dg-final { scan-assembler-not "mov.l\tr\[0-9\],@-r15" } } */, /* { dg-final { scan-assembler-not "mov.l\tr1\[0-4\],@-r15" } } */, /* { dg-final { scan-assembler-times "macl" 2 } } */.
