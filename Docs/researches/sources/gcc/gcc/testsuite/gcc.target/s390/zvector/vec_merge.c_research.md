# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec_merge.c

## Purpose
This file is a GCC testsuite runtime testcase named `vec_merge.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile, run target s390_z14_hw` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down S/390 zVector coverage for the `vec_merge` scenario. The concrete callable surface in the file is main. Scenario-shaping compiler options include -O3 -mzarch -march=z14 -mzvector --save-temps.

## Important APIs/data structures
- Function definitions in the file: main.
- Data-structure surface: vector-oriented type tokens v16qi, uv16qi, v8hi, uv8hi, v4si, uv4si, v4sf, v2di, uv2di, v2df.
- Preprocessor-generated API surface: GEN_MERGE(v16qi, l), GEN_MERGE(v16qi, h), GEN_MERGE(uv16qi, l), GEN_MERGE(uv16qi, h), GEN_MERGE(v8hi, l), GEN_MERGE(v8hi, h), GEN_MERGE(uv8hi, l), GEN_MERGE(uv8hi, h), GEN_MERGE(v4si, l), GEN_MERGE(v4si, h), and 22 more.
- Local macro definitions shaping the testcase: GEN_MERGE, CHECK_MERGE_LO, CHECK_MERGE_HI, CHECK_MERGE.
- Direct include dependencies that provide the effective API: "vec-types.h", <vecintrin.h>.
- GCC attributes participating in semantics or code generation: noinline.
- Builtins exercised directly by the testcase: __builtin_abort.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 2 `for` loop(s), 2 `if` condition(s), 1 `return` site(s).
- Final validation is partly delegated to scan directives such as \tvmrhb\t, \tvmrlb\t, \tvmrhh\t, \tvmrlh\t, \tvmrhf\t, \tvmrlf\t, and 2 more, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are main.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile, run target s390_z14_hw` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z14 -mzvector --save-temps.
- Source-level include dependencies: "vec-types.h", <vecintrin.h>.
- Local macro definitions that shape the testcase: GEN_MERGE, CHECK_MERGE_LO, CHECK_MERGE_HI, CHECK_MERGE.
- Attribute parsing or optimization decisions depend on GCC honoring: noinline.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \tvmrhb\t, \tvmrlb\t, \tvmrhh\t, \tvmrlh\t, \tvmrhf\t, \tvmrlf\t, \tvmrhg\t, \tvmrlg\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- It also depends on neighboring fixture headers such as "vec-types.h", which provide shared macros, typedefs, or loop bodies reused across related tests.
- Builtins like __builtin_abort form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through noinline.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \tvmrhb\t, \tvmrlb\t, \tvmrhh\t, \tvmrlh\t, and 4 more while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do compile, run target s390_z14_hw`.
- In-source build options: -O3 -mzarch -march=z14 -mzvector --save-temps.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "\tvmrhb\t" 2 } } */, /* { dg-final { scan-assembler-times "\tvmrlb\t" 2 } } */, /* { dg-final { scan-assembler-times "\tvmrhh\t" 2 } } */, /* { dg-final { scan-assembler-times "\tvmrlh\t" 2 } } */, /* { dg-final { scan-assembler-times "\tvmrhf\t" 3 } } */, /* { dg-final { scan-assembler-times "\tvmrlf\t" 3 } } */, and 2 more.
