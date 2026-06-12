# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/cstoreti-2.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `cstoreti-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down comparison lowering for signed and unsigned `__int128` results on vector-capable s390 targets. The scenario is shaped by compiler options such as -O2 -march=z17. The visible callable surface is test_le, test_leu, test_lt, test_ltu, test_ge, test_geu, test_gt, test_gtu, test_eq, test_equ, test_ne, test_neu.

## Important APIs/data structures
- Function definitions in the file: test_le, test_leu, test_lt, test_ltu, test_ge, test_geu, test_gt, test_gtu, test_eq, test_equ, test_ne, test_neu.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 12 `return` site(s).
- Final validation is delegated partly to scan directives such as vecq\t, veclq\t, locghile\t, slbgr\t, locghil\t, locghihe\t, and 4 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are test_le, test_leu, test_lt, test_ltu, test_ge, test_geu, test_gt, test_gtu, test_eq, test_equ, test_ne, test_neu.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z17.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vecq\t, veclq\t, locghile\t, slbgr\t, locghil\t, locghihe\t, locghih\t, alcgr\t, and 2 more, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vecq\t, veclq\t, locghile\t, slbgr\t, and 6 more while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=z17.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {vecq\t} 8 } } */, /* { dg-final { scan-assembler-times {veclq\t} 4 } } */, /* { dg-final { scan-assembler-times {locghile\t} 1 } } LE */, /* { dg-final { scan-assembler-times {slbgr\t} 1 } } LEU */, /* { dg-final { scan-assembler-times {locghil\t} 2 } } LT LTU */, /* { dg-final { scan-assembler-times {locghihe\t} 2 } } GE GEU */, and 4 more.
