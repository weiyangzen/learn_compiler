# Research: sources/gcc/gcc/testsuite/gcc.target/s390/usubc-1.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `usubc-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. DejaGNU drives it as a `run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down recognition of subtract-with-borrow idioms built from `__builtin_sub_overflow`. The scenario is shaped by compiler options such as -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized. The visible callable surface is usubc, test_int, usubc_mem, test_int_mem, usubcl, test_long, usubcl_mem, test_long_mem, main.

## Important APIs/data structures
- Function definitions in the file: usubc, test_int, usubc_mem, test_int_mem, usubcl, test_long, usubcl_mem, test_long_mem, main.
- Direct include dependencies: <assert.h>.
- GCC attributes used as part of the contract: noipa.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_sub_overflow.

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.
- Raw source flow-shaping constructs include 5 `return` site(s).
- Final validation is delegated partly to scan directives such as \\tslbr\\t, \\tslb\\t, \\tslbgr\\t, \\tslbg\\t, \\.USUBC \\(, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are usubc, test_int, usubc_mem, test_int_mem, usubcl, test_long, usubcl_mem, test_long_mem, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized.
- Source-level include dependencies: <assert.h>.
- Attribute and ABI-sensitive behavior depends on GCC honoring: noipa.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \\tslbr\\t, \\tslb\\t, \\tslbgr\\t, \\tslbg\\t, \\.USUBC \\(, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Builtins like __builtin_sub_overflow connect the testcase to GCC front-end expansion rules and to hard failure reporting.
- Attribute handling is part of the integration surface through noipa.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \\tslbr\\t, \\tslb\\t, \\tslbgr\\t, \\tslbg\\t, and 1 more while hiding nearby correctness or profitability issues.
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "\\.USUBC \\(" 4 "optimized" { target lp64 } } } */, /* { dg-final { scan-tree-dump-times "\\.USUBC \\(" 2 "optimized" { target { ! lp64 } } } } */, /* { dg-final { scan-assembler-times "\\tslbr\\t" 1 } } */, /* { dg-final { scan-assembler-times "\\tslb\\t" 1 } } */, /* { dg-final { scan-assembler-times "\\tslbgr\\t" 1 { target lp64 } } } */, /* { dg-final { scan-assembler-times "\\tslbg\\t" 1 { target lp64 } } } */.
