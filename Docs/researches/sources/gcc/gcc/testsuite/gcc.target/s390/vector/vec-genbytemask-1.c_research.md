# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-genbytemask-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `vec-genbytemask-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `run` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down S/390 vector coverage for the `vec-genbytemask-1` scenario. The concrete callable surface in the file is foo1, foo2, foo3a, foo3b, foo4, foo5, main. Scenario-shaping compiler options include -O3 -mzarch -march=z13 --save-temps.

## Important APIs/data structures
- Function definitions in the file: foo1, foo2, foo3a, foo3b, foo4, foo5, main.
- Data-structure surface: typedefs uv16qi, uv8hi, uv4si, uv2di, uv1ti, vector-oriented type tokens uv16qi, vector_size, uv8hi, uv4si, uv2di, uv1ti.
- GCC attributes participating in semantics or code generation: vector_size, noinline.
- Builtins exercised directly by the testcase: __builtin_abort.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 6 `if` condition(s), 7 `return` site(s).
- Final validation is partly delegated to scan directives such as vgbm\t%v24,43605, vgbm\t%v24,37830, vgbm\t%v24,43690, vgbm\t%v24,21845, vgbm\t%v24,61605, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo1, foo2, foo3a, foo3b, foo4, foo5, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements s390_vx, int128.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 --save-temps.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size, noinline.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vgbm\t%v24,43605, vgbm\t%v24,37830, vgbm\t%v24,43690, vgbm\t%v24,21845, vgbm\t%v24,61605, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_abort form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through vector_size, noinline.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vgbm\t%v24,43605, vgbm\t%v24,37830, vgbm\t%v24,43690, vgbm\t%v24,21845, and 1 more while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=z13 --save-temps.
- Effective-target gating: s390_vx, int128.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vgbm\t%v24,43605" 1 } } */, /* { dg-final { scan-assembler-times "vgbm\t%v24,37830" 1 } } */, /* { dg-final { scan-assembler-times "vgbm\t%v24,43690" 1 } } */, /* { dg-final { scan-assembler-times "vgbm\t%v24,21845" 1 } } */, /* { dg-final { scan-assembler-times "vgbm\t%v24,61605" 1 } } */.
