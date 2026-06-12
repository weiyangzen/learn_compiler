# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vxe/bitops-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `bitops-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vxe`. DejaGNU drives it as a `run` case, and the embedded directives define the observable success criteria for this S/390 Vector Enhancements Facility scenario. It exists to lock down S/390 Vector Enhancements Facility coverage for the `bitops-1` scenario. The concrete callable surface in the file is not_xor, not_and, or_not, main. Scenario-shaping compiler options include -O3 -mzarch -march=arch12 --save-temps.

## Important APIs/data structures
- Function definitions in the file: not_xor, not_and, or_not, main.
- Data-structure surface: typedefs uv4si, vector-oriented type tokens uv4si, vector_size.
- GCC attributes participating in semantics or code generation: vector_size, noinline.
- Builtins exercised directly by the testcase: __builtin_abort.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 3 `if` condition(s), 4 `return` site(s).
- Final validation is partly delegated to scan directives such as vnx\t%v24,%v24,%v26, vnn\t%v24,%v24,%v26, voc\t%v24,%v24,%v26, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are not_xor, not_and, or_not, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements s390_vxe.
- In-source compiler-option dependencies: -O3 -mzarch -march=arch12 --save-temps.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size, noinline.
- The backend contract being exercised is primarily in the S/390 Vector Enhancements Facility pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vnx\t%v24,%v24,%v26, vnn\t%v24,%v24,%v26, voc\t%v24,%v24,%v26, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_abort form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through vector_size, noinline.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vnx\t%v24,%v24,%v26, vnn\t%v24,%v24,%v26, voc\t%v24,%v24,%v26 while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=arch12 --save-temps.
- Effective-target gating: s390_vxe.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vnx\t%v24,%v24,%v26" 1 } } */, /* { dg-final { scan-assembler-times "vnn\t%v24,%v24,%v26" 1 } } */, /* { dg-final { scan-assembler-times "voc\t%v24,%v24,%v26" 1 } } */.
