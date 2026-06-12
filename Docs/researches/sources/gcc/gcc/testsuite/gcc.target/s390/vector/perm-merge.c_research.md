# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/perm-merge.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `perm-merge.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile, run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down lowering of element interleaving patterns to `vmrh*` and `vmrl*` merge instructions. The scenario is shaped by compiler options such as -O3 -mzarch -march=z14 -mzvector --save-temps. The visible callable surface is main.

## Important APIs/data structures
- Function definitions in the file: main.
- Preprocessor-generated API surface: GEN_MERGE_2(v2di, l, 1), GEN_MERGE_2(v2di, h, 0), GEN_MERGE_2(uv2di, l, 1), GEN_MERGE_2(uv2di, h, 0), GEN_MERGE_2(v2df, l, 1), GEN_MERGE_2(v2df, h, 0), GEN_MERGE_4(v4si, l, 2), GEN_MERGE_4(v4si, h, 0), GEN_MERGE_4(uv4si, l, 2), GEN_MERGE_4(uv4si, h, 0), and 22 more.
- Local macro definitions shaping semantics: GEN_MERGE_2, GEN_MERGE_4, GEN_MERGE_8, GEN_MERGE_16, CHECK_MERGE_LO, CHECK_MERGE_HI, CHECK_MERGE.
- Direct include dependencies: "vec-types.h".
- GCC attributes used as part of the contract: noinline.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_abort.

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.
- Raw source flow-shaping constructs include 2 `for` loop(s), 2 `if` condition(s), 4 `return` site(s).
- Final validation is delegated partly to scan directives such as \tvmrhb\t, \tvmrlb\t, \tvmrhh\t, \tvmrlh\t, \tvmrhf\t, \tvmrlf\t, and 2 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are main.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile, run` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z14 -mzvector --save-temps.
- Source-level include dependencies: "vec-types.h".
- Local macro definitions that shape the testcase: GEN_MERGE_2, GEN_MERGE_4, GEN_MERGE_8, GEN_MERGE_16, CHECK_MERGE_LO, CHECK_MERGE_HI, CHECK_MERGE.
- Attribute and ABI-sensitive behavior depends on GCC honoring: noinline.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \tvmrhb\t, \tvmrlb\t, \tvmrhh\t, \tvmrlh\t, \tvmrhf\t, \tvmrlf\t, \tvmrhg\t, \tvmrlg\t, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Neighboring fixture headers or sibling source inclusions provide shared scaffolding via "vec-types.h".
- Builtins like __builtin_abort connect the testcase to GCC front-end expansion rules and to hard failure reporting.
- Attribute handling is part of the integration surface through noinline.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \tvmrhb\t, \tvmrlb\t, \tvmrhh\t, \tvmrlh\t, and 4 more while hiding nearby correctness or profitability issues.
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do compile, run`.
- In-source build options: -O3 -mzarch -march=z14 -mzvector --save-temps.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "\tvmrhb\t" 2 } } */, /* { dg-final { scan-assembler-times "\tvmrlb\t" 2 } } */, /* { dg-final { scan-assembler-times "\tvmrhh\t" 2 } } */, /* { dg-final { scan-assembler-times "\tvmrlh\t" 2 } } */, /* { dg-final { scan-assembler-times "\tvmrhf\t" 3 } } */, /* { dg-final { scan-assembler-times "\tvmrlf\t" 3 } } */, and 2 more.
