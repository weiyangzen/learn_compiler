# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-splat-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-splat-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down S/390 zVector coverage for the `vec-splat-2` scenario. The concrete callable surface in the file is foo. Scenario-shaping compiler options include -O3 -mzarch -march=z13 -mzvector.

## Important APIs/data structures
- Function definitions in the file: foo.
- File-scope objects, fixtures, or test buffers: v16qi, v8hi, v4si, v2di, uv16qi, uv8hi, uv4si, uv2di.
- Data-structure surface: vector-oriented type tokens v16qi, v8hi, v4si, v2di, uv16qi, uv8hi, uv4si, uv2di.
- Direct include dependencies that provide the effective API: <vecintrin.h>.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as vrepi\t%v.*,-112,0, vrepi\t%v.*,-41,0, vrepi\t%v.*,-32000,1, vrepi\t%v.*,-1536,1, vrepi\t%v.*,-32000,2, vrepi\t%v.*,-1536,2, and 2 more, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 -mzvector.
- Source-level include dependencies: <vecintrin.h>.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vrepi\t%v.*,-112,0, vrepi\t%v.*,-41,0, vrepi\t%v.*,-32000,1, vrepi\t%v.*,-1536,1, vrepi\t%v.*,-32000,2, vrepi\t%v.*,-1536,2, vrepi\t%v.*,-32000,3, vrepi\t%v.*,-1536,3, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vrepi\t%v.*,-112,0, vrepi\t%v.*,-41,0, vrepi\t%v.*,-32000,1, vrepi\t%v.*,-1536,1, and 4 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13 -mzvector.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vrepi\t%v.*,-112,0" 1 } } */, /* { dg-final { scan-assembler-times "vrepi\t%v.*,-41,0" 1 } } */, /* { dg-final { scan-assembler-times "vrepi\t%v.*,-32000,1" 1 } } */, /* { dg-final { scan-assembler-times "vrepi\t%v.*,-1536,1" 1 } } */, /* { dg-final { scan-assembler-times "vrepi\t%v.*,-32000,2" 1 } } */, /* { dg-final { scan-assembler-times "vrepi\t%v.*,-1536,2" 1 } } */, and 2 more.
