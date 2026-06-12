# Research: sources/gcc/gcc/testsuite/gcc.target/s390/usubc-2.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `usubc-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down recognition of subtract-with-borrow idioms built from `__builtin_sub_overflow`. The scenario is shaped by compiler options such as -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized. The effective test surface is largely macro-generated through TEST.

## Important APIs/data structures
- Preprocessor-generated API surface: TEST(int, 1, |), TEST(int, 2, ||), TEST(int, 3, ^), TEST(long, 1, |), TEST(long, 2, ||), TEST(long, 3, ^).
- Local macro definitions shaping semantics: TEST.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_sub_overflow.

## Control flow
- Most effective control flow comes from macro expansion, keeping the wrapper small while steering GCC toward one vectorizer or instruction-selection path.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Final validation is delegated partly to scan directives such as \\tslbr\\t, \\tslbgr\\t, \\.USUBC \\(, so DejaGNU checks compiler artifacts after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized.
- Local macro definitions that shape the testcase: TEST.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \\tslbr\\t, \\tslbgr\\t, \\.USUBC \\(, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Builtins like __builtin_sub_overflow connect the testcase to GCC front-end expansion rules and to hard failure reporting.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \\tslbr\\t, \\tslbgr\\t, \\.USUBC \\( while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=z13 -mzarch -save-temps -fdump-tree-optimized.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "\\.USUBC \\(" 6 "optimized" } } */, /* { dg-final { scan-assembler-times "\\tslbr\\t" 6 { target { ! lp64 } } } } */, /* { dg-final { scan-assembler-times "\\tslbr\\t" 3 { target lp64 } } } */, /* { dg-final { scan-assembler-times "\\tslbgr\\t" 3 { target lp64 } } } */.
