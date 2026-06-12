# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial/s390-vec-length-small.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `s390-vec-length-small.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down the threshold where the loop is too small for profitable s390 length-vectorization. The scenario is shaped by compiler options such as -mzarch -march=z14 -O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops, --param=min-vect-loop-bound=0 --param=vect-partial-vector-usage=2 -fno-trapping-math. The visible callable surface is foo.

## Important APIs/data structures
- Function definitions in the file: foo.
- Local macro definitions shaping semantics: SZ.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `for` loop(s).
- Final validation is delegated partly to scan directives such as lhi\t%r\[0-9\]*,0\n, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -mzarch -march=z14 -O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops, --param=min-vect-loop-bound=0 --param=vect-partial-vector-usage=2 -fno-trapping-math.
- Local macro definitions that shape the testcase: SZ.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially lhi\t%r\[0-9\]*,0\n, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit lhi\t%r\[0-9\]*,0\n while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.
- Exact `vll`/`vstl` counts are sensitive to vectorizer heuristics and cleanup passes, which makes the tests valuable regressors but also somewhat brittle across intentional tuning.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mzarch -march=z14 -O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops, --param=min-vect-loop-bound=0 --param=vect-partial-vector-usage=2 -fno-trapping-math.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "lhi\t%r\[0-9\]*,0\n" 1 } } */.
