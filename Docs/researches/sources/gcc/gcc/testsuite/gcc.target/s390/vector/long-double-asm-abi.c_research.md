# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-asm-abi.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `long-double-asm-abi.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile, run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down inline-assembly constraints and register movement rules for z14 vector long double values. The scenario is shaped by compiler options such as -O3 -march=z14 -mzarch --save-temps. The visible callable surface is xsqrt, main.

## Important APIs/data structures
- Function definitions in the file: xsqrt, main.
- Direct include dependencies: <assert.h>, <stdint.h>.
- GCC attributes used as part of the contract: noipa.
- Inline-assembly templates or opcode fragments: sqxbr\t%0,%1.

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Final validation is delegated partly to scan directives such as \n\tld\t[^\n]*;ld\t[^\n]*\n(#[^\n]*\n)*\tsqxbr\t.*\n(#[^\n]*\n)*\tstd\t[^\n]*\n\tstd\t[^\n]*\n\tbr\t%r14\n, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are xsqrt, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile, run` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z14 -mzarch --save-temps.
- Source-level include dependencies: <assert.h>, <stdint.h>.
- Attribute and ABI-sensitive behavior depends on GCC honoring: noipa.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \n\tld\t[^\n]*;ld\t[^\n]*\n(#[^\n]*\n)*\tsqxbr\t.*\n(#[^\n]*\n)*\tstd\t[^\n]*\n\tstd\t[^\n]*\n\tbr\t%r14\n, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through noipa.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \n\tld\t[^\n]*;ld\t[^\n]*\n(#[^\n]*\n)*\tsqxbr\t.*\n(#[^\n]*\n)*\tstd\t[^\n]*\n\tstd\t[^\n]*\n\tbr\t%r14\n while hiding nearby correctness or profitability issues.
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.
- Inline assembly and exact opcode expectations are brittle against harmless register-allocation or scheduling changes.

## Test/build signals
- Primary harness mode: `dg-do compile, run`.
- In-source build options: -O3 -march=z14 -mzarch --save-temps.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\n\tld\t[^\n]*;ld\t[^\n]*\n(#[^\n]*\n)*\tsqxbr\t.*\n(#[^\n]*\n)*\tstd\t[^\n]*\n\tstd\t[^\n]*\n\tbr\t%r14\n} } } */.
