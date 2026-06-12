# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vlgv-zero-extend-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vlgv-zero-extend-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down S/390 vector coverage for the `vlgv-zero-extend-1` scenario. The effective testcase surface is macro-generated through TEST, TEST1, TEST2, TEST4, TEST8, TEST16. Scenario-shaping compiler options include -O2.

## Important APIs/data structures
- File-scope objects, fixtures, or test buffers: ushort, uint.
- Data-structure surface: typedefs V1QI, V2QI, V4QI, V8QI, V16QI, V1HI, V2HI, V4HI, V8HI, V1SI, V2SI, V4SI, vector-oriented type tokens vector_size.
- Preprocessor-generated API surface: TEST(T, U, 0), TEST(T, U, 1), TEST(T, U, 2), TEST(T, U, 3), TEST(T, U, 4), TEST(T, U, 5), TEST(T, U, 6), TEST(T, U, 7), TEST(T, U, 9), TEST(T, U, 10), and 21 more.
- Local macro definitions shaping the testcase: TEST, TEST1, TEST2, TEST4, TEST8, TEST16.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- Most effective control flow comes from macro expansion, keeping the wrapper small while steering the compiler into one target-specific lowering path.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Final validation is partly delegated to scan directives such as \tllg?[fhc]r\t, so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements s390_mvx.
- In-source compiler-option dependencies: -O2.
- Local macro definitions that shape the testcase: TEST, TEST1, TEST2, TEST4, TEST8, TEST16.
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
