# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-init-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-init-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down Check that the vec_init expander does its job.. The concrete callable surface in the file is f, g, h, i. Scenario-shaping compiler options include -O3 -mzarch -march=z13.

## Important APIs/data structures
- Function definitions in the file: f, g, h, i.
- File-scope objects, fixtures, or test buffers: gld.
- Data-structure surface: typedefs v2df, v2di, v1tf, v1ti, vector-oriented type tokens vector_size, v2df, v2di, v1tf, v1ti.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 4 `return` site(s).
- Final validation is partly delegated to scan directives such as vl\t, vmrhg\t, vlvgp\t, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are f, g, h, i.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements int128.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vl\t, vmrhg\t, vlvgp\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vl\t, vmrhg\t, vlvgp\t while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13.
- Effective-target gating: int128.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vl\t" 2 } } */, /* { dg-final { scan-assembler-times "vmrhg\t" 1 } } */, /* { dg-final { scan-assembler-times "vlvgp\t" 1 } } */.
