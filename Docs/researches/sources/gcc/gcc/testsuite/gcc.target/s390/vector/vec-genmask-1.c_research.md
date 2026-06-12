# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-genmask-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `vec-genmask-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `run` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down S/390 vector coverage for the `vec-genmask-1` scenario. The concrete callable surface in the file is foo1, foo2, foo3a, foo3b, foo4, main. Scenario-shaping compiler options include -O3 -mzarch -march=z13 --save-temps.

## Important APIs/data structures
- Function definitions in the file: foo1, foo2, foo3a, foo3b, foo4, main.
- Data-structure surface: typedefs uv16qi, uv8hi, uv4si, uv2di, vector-oriented type tokens uv16qi, vector_size, uv8hi, uv4si, uv2di.
- GCC attributes participating in semantics or code generation: vector_size, noinline.
- Builtins exercised directly by the testcase: __builtin_abort.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 5 `if` condition(s), 6 `return` site(s).
- Final validation is partly delegated to scan directives such as vgm\t%v24,12,55,3, vgm\t%v24,28,7,2, vgm\t%v24,0,11,1, vgm\t%v24,4,15,1, vgm\t%v24,4,4,0, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo1, foo2, foo3a, foo3b, foo4, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements s390_vx.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 --save-temps.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size, noinline.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vgm\t%v24,12,55,3, vgm\t%v24,28,7,2, vgm\t%v24,0,11,1, vgm\t%v24,4,15,1, vgm\t%v24,4,4,0, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_abort form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through vector_size, noinline.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vgm\t%v24,12,55,3, vgm\t%v24,28,7,2, vgm\t%v24,0,11,1, vgm\t%v24,4,15,1, and 1 more while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=z13 --save-temps.
- Effective-target gating: s390_vx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vgm\t%v24,12,55,3" 1 } } */, /* { dg-final { scan-assembler-times "vgm\t%v24,28,7,2" 1 } } */, /* { dg-final { scan-assembler-times "vgm\t%v24,0,11,1" 1 } } */, /* { dg-final { scan-assembler-times "vgm\t%v24,4,15,1" 1 } } */, /* { dg-final { scan-assembler-times "vgm\t%v24,4,4,0" 1 } } */.
