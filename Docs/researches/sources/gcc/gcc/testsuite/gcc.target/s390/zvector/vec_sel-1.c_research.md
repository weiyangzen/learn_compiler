# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec_sel-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `vec_sel-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `run` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down Each bit of the result vector has the value of the corresponding bit of A if the corresponding bit of C is 0, or the value of the corresponding bit of B otherwise.. The concrete callable surface in the file is emul, main. Scenario-shaping compiler options include -O3 -mzarch -march=z14 -mzvector --save-temps -Wno-attributes.

## Important APIs/data structures
- Function definitions in the file: emul, main.
- Data-structure surface: typedefs v16qi, uv16qi, bv16qi, v8hi, uv8hi, bv8hi, v4si, uv4si, bv4si, v2di, uv2di, bv2di, and 2 more, vector-oriented type tokens v16qi, uv16qi, bv16qi, v8hi, uv8hi, bv8hi, v4si, uv4si, bv4si, v2di, uv2di, bv2di, and 8 more.
- Preprocessor-generated API surface: GENFUNC(vec_sel_b8_a, bv16qi, uv16qi), GENFUNC(vec_sel_b8_b, bv16qi, bv16qi), GENFUNC(vec_sel_s8_a, v16qi, uv16qi), GENFUNC(vec_sel_s8_b, v16qi, bv16qi), GENFUNC(vec_sel_u8_a, uv16qi, uv16qi), GENFUNC(vec_sel_u8_b, uv16qi, bv16qi), GENFUNC(vec_sel_b16_a, bv8hi, uv8hi), GENFUNC(vec_sel_b16_b, bv8hi, bv8hi), GENFUNC(vec_sel_s16_a, v8hi, uv8hi), GENFUNC(vec_sel_s16_b, v8hi, bv8hi), and 46 more.
- Local macro definitions shaping the testcase: NUM_CONSTS, GENFUNC, TESTFUNC.
- Direct include dependencies that provide the effective API: <string.h>, <vecintrin.h>.
- GCC attributes participating in semantics or code generation: noinline, noclone, target, arch, zEC12, always_inline.
- Builtins exercised directly by the testcase: __builtin_abort.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 4 `for` loop(s), 3 `if` condition(s), 2 `return` site(s).
- Final validation is partly delegated to scan directives such as \n\tvsel\t, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are emul, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements s390_vxe.
- In-source compiler-option dependencies: -O3 -mzarch -march=z14 -mzvector --save-temps -Wno-attributes.
- Source-level include dependencies: <string.h>, <vecintrin.h>.
- Local macro definitions that shape the testcase: NUM_CONSTS, GENFUNC, TESTFUNC.
- Attribute parsing or optimization decisions depend on GCC honoring: noinline, noclone, target, arch, zEC12, always_inline.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \n\tvsel\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_abort form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through noinline, noclone, target, arch, zEC12, always_inline.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \n\tvsel\t while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=z14 -mzvector --save-temps -Wno-attributes.
- Effective-target gating: s390_vxe.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\n\tvsel\t} } } */.
