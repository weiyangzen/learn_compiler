# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/perm-vpdi.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `perm-vpdi.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down permutation lowering to `vpdi` for simple lane rearrangements. The scenario is shaped by compiler options such as -O3 -mzarch -march=z14 -mzvector --save-temps. The visible callable surface is main.

## Important APIs/data structures
- Function definitions in the file: main.
- Preprocessor-generated API surface: GEN_PERMI_BITS(VEC_TYPE, 0), GEN_PERMI_BITS(VEC_TYPE, 1), GEN_PERMI_BITS(VEC_TYPE, 2), GEN_PERMI_BITS(VEC_TYPE, 3), GEN_PERMI(v2di), GEN_PERMI(uv2di), GEN_PERMI(v2df), CHECK_PERMI_BITS(VEC_TYPE, 0), CHECK_PERMI_BITS(VEC_TYPE, 1), CHECK_PERMI_BITS(VEC_TYPE, 2), and 4 more.
- Local macro definitions shaping semantics: GEN_PERMI_BITS, GEN_PERMI, CHECK_PERMI_BITS, CHECK_PERMI.
- Direct include dependencies: "vec-types.h", <vecintrin.h>.
- GCC attributes used as part of the contract: noinline.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_abort.

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.
- Raw source flow-shaping constructs include 1 `if` condition(s), 1 `return` site(s).
- Final validation is delegated partly to scan directives such as \tvmrhg\t, \tvmrlg\t, \tvpdi\t, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z14 -mzvector --save-temps.
- Source-level include dependencies: "vec-types.h", <vecintrin.h>.
- Local macro definitions that shape the testcase: GEN_PERMI_BITS, GEN_PERMI, CHECK_PERMI_BITS, CHECK_PERMI.
- Attribute and ABI-sensitive behavior depends on GCC honoring: noinline.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \tvmrhg\t, \tvmrlg\t, \tvpdi\t, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Neighboring fixture headers or sibling source inclusions provide shared scaffolding via "vec-types.h".
- Builtins like __builtin_abort connect the testcase to GCC front-end expansion rules and to hard failure reporting.
- Attribute handling is part of the integration surface through noinline.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \tvmrhg\t, \tvmrlg\t, \tvpdi\t while hiding nearby correctness or profitability issues.
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=z14 -mzvector --save-temps.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "\tvmrhg\t" 3 } } */, /* { dg-final { scan-assembler-times "\tvmrlg\t" 3 } } */, /* { dg-final { scan-assembler-times "\tvpdi\t" 6 } } */.
