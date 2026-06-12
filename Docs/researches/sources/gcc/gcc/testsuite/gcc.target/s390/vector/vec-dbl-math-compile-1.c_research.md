# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-dbl-math-compile-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-dbl-math-compile-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down S/390 vector coverage for the `vec-dbl-math-compile-1` scenario. The concrete callable surface in the file is adddbl, subdbl, muldbl, divdbl, fmadbl, fmsdbl. Scenario-shaping compiler options include -O3 -mzarch -march=z13 --save-temps.

## Important APIs/data structures
- Function definitions in the file: adddbl, subdbl, muldbl, divdbl, fmadbl, fmsdbl.
- Data-structure surface: typedefs v2df, vector-oriented type tokens vector_size, v2df.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 6 `return` site(s).
- Final validation is partly delegated to scan directives such as vfadb, vfsdb, vfmdb, vfd, vfma, vfms, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are adddbl, subdbl, muldbl, divdbl, fmadbl, fmsdbl.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 --save-temps.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vfadb, vfsdb, vfmdb, vfd, vfma, vfms, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vfadb, vfsdb, vfmdb, vfd, and 2 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O3 -mzarch -march=z13 --save-temps.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vfadb" 1 } } */, /* { dg-final { scan-assembler-times "vfsdb" 1 } } */, /* { dg-final { scan-assembler-times "vfmdb" 1 } } */, /* { dg-final { scan-assembler-times "vfd" 1 } } */, /* { dg-final { scan-assembler-times "vfma" 1 } } */, /* { dg-final { scan-assembler-times "vfms" 1 } } */.
