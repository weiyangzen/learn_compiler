# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/cstoreti-1.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `cstoreti-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down comparison lowering for signed and unsigned `__int128` results on vector-capable s390 targets. The scenario is shaped by compiler options such as -O2 -march=z13. The visible callable surface is test_le, test_leu, test_lt, test_ltu, test_ge, test_geu, test_gt, test_gtu, test_eq, test_equ, test_ne, test_neu.

## Important APIs/data structures
- Function definitions in the file: test_le, test_leu, test_lt, test_ltu, test_ge, test_geu, test_gt, test_gtu, test_eq, test_equ, test_ne, test_neu.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 12 `return` site(s).
- Final validation is delegated partly to scan directives such as vceqgs\t, locghie\t, locghine\t, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are test_le, test_leu, test_lt, test_ltu, test_ge, test_geu, test_gt, test_gtu, test_eq, test_equ, test_ne, test_neu.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z13.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vceqgs\t, locghie\t, locghine\t, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vceqgs\t, locghie\t, locghine\t while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=z13.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" } } */, /* { dg-final { scan-assembler-times {vceqgs\t} 4 } } */, /* { dg-final { scan-assembler-times {locghie\t} 2 } } */, /* { dg-final { scan-assembler-times {locghine\t} 2 } } */.
