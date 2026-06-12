# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-nopeel-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-nopeel-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down S/390 vector coverage for the `vec-nopeel-2` scenario. The concrete callable surface in the file is foo. Scenario-shaping compiler options include -O2 -mzarch -march=z13 -ftree-vectorize -fdump-tree-vect-details -fvect-cost-model=dynamic.

## Important APIs/data structures
- Function definitions in the file: foo.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `for` loop(s).
- Final validation is partly delegated to scan directives such as vectorized 1 loops, Vectorizing an unaligned access, so DejaGNU performs the last observable check after compilation.
- Dump-file assertions target compiler phases named vect.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements s390_vx.
- In-source compiler-option dependencies: -O2 -mzarch -march=z13 -ftree-vectorize -fdump-tree-vect-details -fvect-cost-model=dynamic.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vectorized 1 loops, Vectorizing an unaligned access, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vectorized 1 loops, Vectorizing an unaligned access while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -mzarch -march=z13 -ftree-vectorize -fdump-tree-vect-details -fvect-cost-model=dynamic.
- Effective-target gating: s390_vx.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "vectorized 1 loops" 1 "vect" } } */, /* { dg-final { scan-tree-dump "Vectorizing an unaligned access" "vect" } } */.
- Dump-file expectations touch compiler phases named vect.
