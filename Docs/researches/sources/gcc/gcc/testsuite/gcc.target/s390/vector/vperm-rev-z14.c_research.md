# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vperm-rev-z14.c

## Purpose
This file is a GCC testsuite runtime testcase named `vperm-rev-z14.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `run target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down Make sure that the reverse permute patterns are optimized correctly.. The concrete callable surface in the file is reversel, reversed, reversei, reversef, main. Scenario-shaping compiler options include -O2 -march=z14 -mzarch -fno-unroll-loops -save-temps.

## Important APIs/data structures
- Function definitions in the file: reversel, reversed, reversei, reversef, main.
- Direct include dependencies that provide the effective API: <assert.h>.
- GCC attributes participating in semantics or code generation: noipa.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 6 `for` loop(s).
- Final validation is partly delegated to scan directives such as vpdi\t, verllg\t, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are reversel, reversed, reversei, reversef, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -march=z14 -mzarch -fno-unroll-loops -save-temps.
- Source-level include dependencies: <assert.h>.
- Attribute parsing or optimization decisions depend on GCC honoring: noipa.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vpdi\t, verllg\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through noipa.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vpdi\t, verllg\t while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run target s390*-*-*`.
- In-source build options: -O2 -march=z14 -mzarch -fno-unroll-loops -save-temps.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vpdi\t" 4 } } */, /* { dg-final { scan-assembler-times "verllg\t" 2 } } */.
