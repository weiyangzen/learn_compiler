# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec_permi.c

## Purpose
This file is a GCC testsuite runtime testcase named `vec_permi.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile, run target s390_z13_hw` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down * The vector intrinsic vec_permi(a, b, c) chooses one of the two eight-byte * vector elements in each of a and b, depending on the value of c. The valid * values for c differ from the encoding for the M4 field in assembly and in the * binary instruction. * * selection | c | encoding in assembly * a[0] b[0] | 0 | 0 -> vmrhg * a[0] b[1] | 1 | 1 * a[1] b[0] | 2 | 4 * a[1] b[1] | 3 | 5 -> vmrlg * * (i.e., indices a[i] b[j] are encoded for c as (i<<1) | j, yet for the * M4 field as (i<<2) | j.. The concrete callable surface in the file is main. Scenario-shaping compiler options include -O3 -mzarch -march=z13 -mzvector --save-temps.

## Important APIs/data structures
- Function definitions in the file: main.
- Data-structure surface: vector-oriented type tokens v2di, uv2di, v2df.
- Preprocessor-generated API surface: GEN_PERMI_BITS(VEC_TYPE, 0), GEN_PERMI_BITS(VEC_TYPE, 1), GEN_PERMI_BITS(VEC_TYPE, 2), GEN_PERMI_BITS(VEC_TYPE, 3), GEN_PERMI(v2di), GEN_PERMI(uv2di), GEN_PERMI(v2df), CHECK_PERMI_BITS(VEC_TYPE, 0), CHECK_PERMI_BITS(VEC_TYPE, 1), CHECK_PERMI_BITS(VEC_TYPE, 2), and 4 more.
- Local macro definitions shaping the testcase: GEN_PERMI_BITS, GEN_PERMI, CHECK_PERMI_BITS, CHECK_PERMI.
- Direct include dependencies that provide the effective API: "vec-types.h", <vecintrin.h>.
- GCC attributes participating in semantics or code generation: noinline.
- Builtins exercised directly by the testcase: __builtin_abort.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 1 `if` condition(s), 1 `return` site(s).
- Final validation is partly delegated to scan directives such as \tvmrhg\t, \tvmrlg\t, \tvpdi\t, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are main.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile, run target s390_z13_hw` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 -mzvector --save-temps.
- Source-level include dependencies: "vec-types.h", <vecintrin.h>.
- Local macro definitions that shape the testcase: GEN_PERMI_BITS, GEN_PERMI, CHECK_PERMI_BITS, CHECK_PERMI.
- Attribute parsing or optimization decisions depend on GCC honoring: noinline.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \tvmrhg\t, \tvmrlg\t, \tvpdi\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- It also depends on neighboring fixture headers such as "vec-types.h", which provide shared macros, typedefs, or loop bodies reused across related tests.
- Builtins like __builtin_abort form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through noinline.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \tvmrhg\t, \tvmrlg\t, \tvpdi\t while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do compile, run target s390_z13_hw`.
- In-source build options: -O3 -mzarch -march=z13 -mzvector --save-temps.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "\tvmrhg\t" 3 } } */, /* { dg-final { scan-assembler-times "\tvmrlg\t" 3 } } */, /* { dg-final { scan-assembler-times "\tvpdi\t" 6 } } */.
