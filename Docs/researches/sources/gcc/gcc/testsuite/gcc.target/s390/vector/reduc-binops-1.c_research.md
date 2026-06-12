# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/reduc-binops-1.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `reduc-binops-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vectorized reductions for bitwise AND, IOR, and XOR. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13 -ftree-vectorize -fdump-tree-optimized. The effective test surface is largely macro-generated through T.

## Important APIs/data structures
- Preprocessor-generated API surface: T(char,16), T(short, 8), T(int,4), T(long,4).
- Local macro definitions shaping semantics: T.

## Control flow
- Most effective control flow comes from macro expansion, keeping the wrapper small while steering GCC toward one vectorizer or instruction-selection path.
- Raw source flow-shaping constructs include 3 `for` loop(s), 3 `return` site(s).
- Final validation is delegated partly to scan directives such as \.REDUC_AND, \.REDUC_IOR, \.REDUC_XOR, so DejaGNU checks compiler artifacts after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 -ftree-vectorize -fdump-tree-optimized.
- Local macro definitions that shape the testcase: T.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \.REDUC_AND, \.REDUC_IOR, \.REDUC_XOR, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \.REDUC_AND, \.REDUC_IOR, \.REDUC_XOR while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13 -ftree-vectorize -fdump-tree-optimized.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "\.REDUC_AND" 4 "optimized" } } */, /* { dg-final { scan-tree-dump-times "\.REDUC_IOR" 4 "optimized" } } */, /* { dg-final { scan-tree-dump-times "\.REDUC_XOR" 4 "optimized" } } */.
