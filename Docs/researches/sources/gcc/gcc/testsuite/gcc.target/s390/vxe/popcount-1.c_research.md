# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vxe/popcount-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `popcount-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vxe`. DejaGNU drives it as a `run` case, and the embedded directives define the observable success criteria for this S/390 Vector Enhancements Facility scenario. It exists to lock down Vectorization currently only works for v4si. v8hi at least uses 2x vpopctf but no vpopcth.. The concrete callable surface in the file is vpopctb, vpopcth, vpopctf, vpopctg, main, __builtin_s390_vec_any_ne. Scenario-shaping compiler options include -O3 -mzarch -march=arch12 --save-temps.

## Important APIs/data structures
- Function definitions in the file: vpopctb, vpopcth, vpopctf, vpopctg, main, __builtin_s390_vec_any_ne.
- Data-structure surface: typedefs uv16qi, uv8hi, uv4si, uv2di, vector-oriented type tokens uv16qi, vector_size, uv8hi, uv4si, uv2di.
- GCC attributes participating in semantics or code generation: vector_size, noinline.
- Builtins exercised directly by the testcase: __builtin_popcount, __builtin_s390_vec_any_ne, __builtin_abort.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 4 `for` loop(s), 4 `if` condition(s), 5 `return` site(s).
- Final validation is partly delegated to scan directives such as vpopctb\t%v24,%v24, vpopcth\t%v24,%v24, vpopctf\t%v24,%v24, vpopctg\t%v24,%v24, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are vpopctb, vpopcth, vpopctf, vpopctg, main, __builtin_s390_vec_any_ne.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements s390_vxe.
- In-source compiler-option dependencies: -O3 -mzarch -march=arch12 --save-temps.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size, noinline.
- The backend contract being exercised is primarily in the S/390 Vector Enhancements Facility pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vpopctb\t%v24,%v24, vpopcth\t%v24,%v24, vpopctf\t%v24,%v24, vpopctg\t%v24,%v24, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_popcount, __builtin_s390_vec_any_ne, __builtin_abort form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through vector_size, noinline.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vpopctb\t%v24,%v24, vpopcth\t%v24,%v24, vpopctf\t%v24,%v24, vpopctg\t%v24,%v24 while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=arch12 --save-temps.
- Effective-target gating: s390_vxe.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "vpopctb\t%v24,%v24" } } */, /* { dg-final { scan-assembler "vpopcth\t%v24,%v24" } } */, /* { dg-final { scan-assembler "vpopctf\t%v24,%v24" } } */, /* { dg-final { scan-assembler "vpopctg\t%v24,%v24" { xfail *-*-* } } } */.
