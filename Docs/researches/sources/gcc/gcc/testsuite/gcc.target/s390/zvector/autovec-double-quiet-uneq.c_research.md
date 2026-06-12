# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/autovec-double-quiet-uneq.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `autovec-double-quiet-uneq.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down S/390 zVector coverage for the `autovec-double-quiet-uneq` scenario. Scenario-shaping compiler options include -O3 -march=z13 -mzvector -mzarch -fno-unroll-loops.

## Important APIs/data structures
- Direct include dependencies that provide the effective API: "autovec.h".

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as \n\tvzero\t, \n\tvgm\t%v[0-9]+,[0-9]+,[0-9]+,3, \n\tvfchdb\t, \n\tvo\t, \n\tvsel\t, \n\tvx\t, so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z13 -mzvector -mzarch -fno-unroll-loops.
- Source-level include dependencies: "autovec.h".
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \n\tvzero\t, \n\tvgm\t%v[0-9]+,[0-9]+,[0-9]+,3, \n\tvfchdb\t, \n\tvo\t, \n\tvsel\t, \n\tvx\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- It also depends on neighboring fixture headers such as "autovec.h", which provide shared macros, typedefs, or loop bodies reused across related tests.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \n\tvzero\t, \n\tvgm\t%v[0-9]+,[0-9]+,[0-9]+,3, \n\tvfchdb\t, \n\tvo\t, and 2 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -march=z13 -mzvector -mzarch -fno-unroll-loops.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\n\tvzero\t} } } */, /* { dg-final { scan-assembler {\n\tvgm\t%v[0-9]+,[0-9]+,[0-9]+,3} } } */, /* { dg-final { scan-assembler-times {\n\tvfchdb\t} 2 } } */, /* { dg-final { scan-assembler {\n\tvo\t} } } */, /* { dg-final { scan-assembler {\n\tvsel\t} } } */, /* { dg-final { scan-assembler-not {\n\tvx\t} } } */.
