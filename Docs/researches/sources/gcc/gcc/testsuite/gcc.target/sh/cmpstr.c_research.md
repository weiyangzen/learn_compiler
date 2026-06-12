# Research: sources/gcc/gcc/testsuite/gcc.target/sh/cmpstr.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `cmpstr.c` under `sources/gcc/gcc/testsuite/gcc.target/sh`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this SuperH backend scenario. It exists to lock down Check that the __builtin_strcmp function is inlined with cmp/str when optimizing for speed.. The concrete callable surface in the file is test00, test01, test03. Scenario-shaping compiler options include -O2.

## Important APIs/data structures
- Function definitions in the file: test00, test01, test03.
- Builtins exercised directly by the testcase: __builtin_strcmp, __builtin_assume_aligned.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 3 `return` site(s).
- Final validation is partly delegated to scan directives such as jmp, cmp/str, tst\t#3, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are test00, test01, test03.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2.
- The backend contract being exercised is primarily in the SuperH backend pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially jmp, cmp/str, tst\t#3, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_strcmp, __builtin_assume_aligned form the direct bridge between C source and target-specific expand/lower logic.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit jmp, cmp/str, tst\t#3 while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "jmp" } } */, /* { dg-final { scan-assembler-times "cmp/str" 3 } } */, /* { dg-final { scan-assembler-times "tst\t#3" 2 } } */.
