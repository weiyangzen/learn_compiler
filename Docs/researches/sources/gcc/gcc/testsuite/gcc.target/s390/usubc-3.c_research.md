# Research: sources/gcc/gcc/testsuite/gcc.target/s390/usubc-3.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `usubc-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down recognition of subtract-with-borrow idioms built from `__builtin_sub_overflow`. The scenario is shaped by compiler options such as -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized. The visible callable surface is usubc, test.

## Important APIs/data structures
- Function definitions in the file: usubc, test.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_sub_overflow.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Final validation is delegated partly to scan directives such as slg\t, alcgr\t, slbg\t, sl\t, alcr\t, slb\t, and 2 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are usubc, test.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially slg\t, alcgr\t, slbg\t, sl\t, alcr\t, slb\t, \\.USUBC \\(\[^,\]+, \[^,\]+, 0\\), \\.USUBC \\(\[^,\]+, \[^,\]+, _.+\\), which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Builtins like __builtin_sub_overflow connect the testcase to GCC front-end expansion rules and to hard failure reporting.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit slg\t, alcgr\t, slbg\t, sl\t, and 4 more while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "\\.USUBC \\(\[^,\]+, \[^,\]+, 0\\)" 1 "optimized" } } */, /* { dg-final { scan-tree-dump-times "\\.USUBC \\(\[^,\]+, \[^,\]+, _.+\\)" 1 "optimized" } } */, /* { dg-final { scan-assembler-times "slg\t" 1 { target lp64 } } } */, /* { dg-final { scan-assembler-times "alcgr\t" 1 { target lp64 } } } */, /* { dg-final { scan-assembler-times "slbg\t" 1 { target lp64 } } } */, /* { dg-final { scan-assembler-times "sl\t" 1 { target { ! lp64 } } } } */, and 2 more.
