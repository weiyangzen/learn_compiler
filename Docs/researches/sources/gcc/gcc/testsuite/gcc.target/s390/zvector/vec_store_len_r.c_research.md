# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec_store_len_r.c

## Purpose
This file is a GCC testsuite runtime testcase named `vec_store_len_r.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `run` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down Proceeding from left to right, the specified number (LEN+1) of rightmost bytes from SOURCE are stored in TARGET.. The concrete callable surface in the file is emul, vec_store_len_r_reg, vec_store_len_r_mem, GEN_CONST_FUNC. Scenario-shaping compiler options include -O3 -mzarch -march=arch13 -mzvector --save-temps.

## Important APIs/data structures
- Function definitions in the file: emul, vec_store_len_r_reg, vec_store_len_r_mem, GEN_CONST_FUNC.
- File-scope objects, fixtures, or test buffers: test_len.
- Data-structure surface: typedefs uv16qi, vector-oriented type tokens uv16qi.
- Preprocessor-generated API surface: GEN_CONST_FUNC(0), GEN_CONST_FUNC(12), GEN_CONST_FUNC(18), GEN_CONST_TEST(0), GEN_CONST_TEST(12), GEN_CONST_TEST(18).
- Local macro definitions shaping the testcase: NUM_TEST_LENGTHS, GEN_CONST_FUNC, GEN_CONST_TEST.
- Direct include dependencies that provide the effective API: <string.h>, <vecintrin.h>.
- GCC attributes participating in semantics or code generation: noinline, noclone, target, arch, zEC12.
- Builtins exercised directly by the testcase: __builtin_abort.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 2 `for` loop(s), 4 `if` condition(s), 1 `return` site(s).
- Final validation is partly delegated to scan directives such as vstrlr\t, vstrl\t, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are emul, vec_store_len_r_reg, vec_store_len_r_mem, GEN_CONST_FUNC.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements s390_vxe2.
- In-source compiler-option dependencies: -O3 -mzarch -march=arch13 -mzvector --save-temps.
- Source-level include dependencies: <string.h>, <vecintrin.h>.
- Local macro definitions that shape the testcase: NUM_TEST_LENGTHS, GEN_CONST_FUNC, GEN_CONST_TEST.
- Attribute parsing or optimization decisions depend on GCC honoring: noinline, noclone, target, arch, zEC12.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vstrlr\t, vstrl\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_abort form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through noinline, noclone, target, arch, zEC12.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vstrlr\t, vstrl\t while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=arch13 -mzvector --save-temps.
- Effective-target gating: s390_vxe2.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vstrlr\t" 2 } } */, /* { dg-final { scan-assembler-times "vstrl\t" 2 } } */.
