# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-wftcixb-1.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `long-double-wftcixb-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down instruction selection for z14 long-double arithmetic helper kernels. The scenario is shaped by compiler options such as -O1 -march=z14 -mzarch. The visible callable surface is c.

## Important APIs/data structures
- Function definitions in the file: c.
- File-scope objects, TLS variables, or fixtures: b.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_isinf.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `if` condition(s).
- Final validation is delegated partly to scan directives such as \n\twftcixb\t, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are c.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O1 -march=z14 -mzarch.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \n\twftcixb\t, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Builtins like __builtin_isinf connect the testcase to GCC front-end expansion rules and to hard failure reporting.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \n\twftcixb\t while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O1 -march=z14 -mzarch.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\n\twftcixb\t} } } */.
