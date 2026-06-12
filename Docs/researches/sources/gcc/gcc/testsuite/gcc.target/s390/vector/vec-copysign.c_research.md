# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-copysign.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-copysign.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down S/390 vector coverage for the `vec-copysign` scenario. The concrete callable surface in the file is foo, foof. Scenario-shaping compiler options include -O2 -ftree-vectorize -mzarch -fno-unroll-loops.

## Important APIs/data structures
- Function definitions in the file: foo, foof.
- File-scope objects, fixtures, or test buffers: r, rf.
- Local macro definitions shaping the testcase: N.
- Direct include dependencies that provide the effective API: <math.h>.
- GCC attributes participating in semantics or code generation: __target__, arch, z13, z14.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 2 `for` loop(s).
- Final validation is partly delegated to scan directives such as vgm\t%v[0-9]+,[0-9]+,[0-9]+,3, vgm\t%v[0-9]+,[0-9]+,[0-9]+,2, vsel, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo, foof.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -ftree-vectorize -mzarch -fno-unroll-loops.
- Source-level include dependencies: <math.h>.
- Local macro definitions that shape the testcase: N.
- Attribute parsing or optimization decisions depend on GCC honoring: __target__, arch, z13, z14.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vgm\t%v[0-9]+,[0-9]+,[0-9]+,3, vgm\t%v[0-9]+,[0-9]+,[0-9]+,2, vsel, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through __target__, arch, z13, z14.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vgm\t%v[0-9]+,[0-9]+,[0-9]+,3, vgm\t%v[0-9]+,[0-9]+,[0-9]+,2, vsel while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O2 -ftree-vectorize -mzarch -fno-unroll-loops.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {vgm\t%v[0-9]+,[0-9]+,[0-9]+,3} 1 } } */, /* { dg-final { scan-assembler-times {vgm\t%v[0-9]+,[0-9]+,[0-9]+,2} 1 } } */, /* { dg-final { scan-assembler-times {vsel} 2 } } */.
