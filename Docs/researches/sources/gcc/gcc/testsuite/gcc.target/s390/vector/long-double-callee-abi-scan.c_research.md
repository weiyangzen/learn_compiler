# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-callee-abi-scan.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `long-double-callee-abi-scan.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down callee-side varargs and parameter passing for z14 vector long double ABI support. The scenario is shaped by compiler options such as -O3 -march=z14 -mzarch -fno-unroll-loops. The visible callable surface is long_double_callee.

## Important APIs/data structures
- Function definitions in the file: long_double_callee.
- Direct include dependencies: <stdarg.h>.
- GCC attributes used as part of the contract: noipa, used.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `for` loop(s), 1 `return` site(s).
- Final validation is delegated partly to scan directives such as \n\tvl\t, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are long_double_callee.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z14 -mzarch -fno-unroll-loops.
- Source-level include dependencies: <stdarg.h>.
- Attribute and ABI-sensitive behavior depends on GCC honoring: noipa, used.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \n\tvl\t, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through noipa, used.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \n\tvl\t while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -march=z14 -mzarch -fno-unroll-loops.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {\n\tvl\t} 3 } } */.
