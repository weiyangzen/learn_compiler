# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vlgv-zero-extend-2.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vlgv-zero-extend-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down S/390 vector coverage for the `vlgv-zero-extend-2` scenario. The effective testcase surface is macro-generated through TEST. Scenario-shaping compiler options include -O2.

## Important APIs/data structures
- Data-structure surface: typedefs V1QI, V2QI, V4QI, V8QI, V16QI, V1HI, V2HI, V4HI, V8HI, V1SI, V2SI, V4SI, vector-oriented type tokens vector_size.
- Preprocessor-generated API surface: TEST(char, V1QI), TEST(char, V2QI), TEST(char, V4QI), TEST(char, V8QI), TEST(char, V16QI), TEST(short, V1HI), TEST(short, V2HI), TEST(short, V4HI), TEST(short, V8HI), TEST(int, V1SI), and 2 more.
- Local macro definitions shaping the testcase: TEST.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- Most effective control flow comes from macro expansion, keeping the wrapper small while steering the compiler into one target-specific lowering path.
- Final validation is partly delegated to scan directives such as \tllg?[fhc]r\t, so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements s390_mvx.
- In-source compiler-option dependencies: -O2.
- Local macro definitions that shape the testcase: TEST.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \tllg?[fhc]r\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \tllg?[fhc]r\t while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2.
- Effective-target gating: s390_mvx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not {\tllg?[fhc]r\t} } } */.
