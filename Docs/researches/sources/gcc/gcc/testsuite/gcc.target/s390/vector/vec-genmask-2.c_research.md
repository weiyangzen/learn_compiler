# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-genmask-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-genmask-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down The elements differ.. The concrete callable surface in the file is foo1, foo2, foo3a, foo3b, foo4, foo5. Scenario-shaping compiler options include -O3 -mzarch -march=z13.

## Important APIs/data structures
- Function definitions in the file: foo1, foo2, foo3a, foo3b, foo4, foo5.
- Data-structure surface: typedefs uv16qi, uv8hi, uv4si, uv2di, uv1ti, vector-oriented type tokens uv16qi, vector_size, uv8hi, uv4si, uv2di, uv1ti.
- GCC attributes participating in semantics or code generation: vector_size, noinline.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 6 `return` site(s).
- Final validation is partly delegated to scan directives such as vgm, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo1, foo2, foo3a, foo3b, foo4, foo5.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements int128.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size, noinline.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vgm, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through vector_size, noinline.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vgm while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13.
- Effective-target gating: int128.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "vgm" } } */.
