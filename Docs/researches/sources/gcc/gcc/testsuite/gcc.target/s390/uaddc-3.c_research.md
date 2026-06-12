# Research: sources/gcc/gcc/testsuite/gcc.target/s390/uaddc-3.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `uaddc-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down recognition of add-with-carry idioms built from `__builtin_add_overflow`. The scenario is shaped by compiler options such as -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized. The visible callable surface is uaddc, test.

## Important APIs/data structures
- Function definitions in the file: uaddc, test.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_add_overflow.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Final validation is delegated partly to scan directives such as alg\t, ag\t, al\t, a\t, \\.UADDC \\(\[^,\]+, \[^,\]+, 0\\), \\.UADDC \\(\[^,\]+, \[^,\]+, _.+\\), so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are uaddc, test.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially alg\t, ag\t, al\t, a\t, \\.UADDC \\(\[^,\]+, \[^,\]+, 0\\), \\.UADDC \\(\[^,\]+, \[^,\]+, _.+\\), which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Builtins like __builtin_add_overflow connect the testcase to GCC front-end expansion rules and to hard failure reporting.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit alg\t, ag\t, al\t, a\t, and 2 more while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "\\.UADDC \\(\[^,\]+, \[^,\]+, 0\\)" 1 "optimized" } } */, /* { dg-final { scan-tree-dump-times "\\.UADDC \\(\[^,\]+, \[^,\]+, _.+\\)" 1 "optimized" } } */, /* { dg-final { scan-assembler-times "alg\t" 1 { target lp64 } } } */, /* { dg-final { scan-assembler-times "ag\t" 2 { target lp64 } } } */, /* { dg-final { scan-assembler-times "al\t" 1 { target { ! lp64 } } } } */, /* { dg-final { scan-assembler-times "a\t" 2 { target { ! lp64 } } } } */.
