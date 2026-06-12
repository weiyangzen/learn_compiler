# Research: sources/gcc/gcc/testsuite/gcc.target/sh/mfmovd.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `mfmovd.c` under `sources/gcc/gcc/testsuite/gcc.target/sh`. DejaGNU drives it as a `compile target double_fpu` case, and the embedded directives define the observable success criteria for this SuperH backend scenario. It exists to lock down Verify that we generate fmov.d instructions to move doubles when -mfmovd option is enabled.. The concrete callable surface in the file is f, f2. Scenario-shaping compiler options include -mfmovd.

## Important APIs/data structures
- Function definitions in the file: f, f2.
- File-scope objects, fixtures, or test buffers: g, h.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as fmov.d, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are f, f2.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target double_fpu` with effective-target requirements none.
- In-source compiler-option dependencies: -mfmovd.
- The backend contract being exercised is primarily in the SuperH backend pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially fmov.d, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit fmov.d while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target double_fpu`.
- In-source build options: -mfmovd.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "fmov.d" } } */.
