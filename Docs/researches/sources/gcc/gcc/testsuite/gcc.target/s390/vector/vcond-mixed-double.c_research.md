# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vcond-mixed-double.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `vcond-mixed-double.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector conditional selection and compare/mask lowering on mixed element types. The scenario is shaped by compiler options such as -O2 -march=z14 -mzarch -ftree-vectorize -fdump-tree-vect-details. The visible callable surface is foold, foodl, foold2, foold3.

## Important APIs/data structures
- Function definitions in the file: foold, foodl, foold2, foold3.
- File-scope objects, TLS variables, or fixtures: xd, zd, wd, xl, zl, wl.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 4 `for` loop(s).
- Final validation is delegated partly to scan directives such as vectorized 1 loops, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are foold, foodl, foold2, foold3.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z14 -mzarch -ftree-vectorize -fdump-tree-vect-details.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vectorized 1 loops, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vectorized 1 loops while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=z14 -mzarch -ftree-vectorize -fdump-tree-vect-details.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "vectorized 1 loops" 4 "vect" } } */.
