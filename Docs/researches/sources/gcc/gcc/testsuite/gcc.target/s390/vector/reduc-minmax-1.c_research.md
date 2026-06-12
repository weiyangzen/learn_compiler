# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/reduc-minmax-1.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `reduc-minmax-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vectorized min/max reductions across integer and floating-point element types. The scenario is shaped by compiler options such as -O3 -mzarch -march=z14 -ftree-vectorize -fdump-tree-optimized -fno-trapping-math. The visible callable surface is reduce_umax_char, reduce_umin_char, reduce_umax_short, reduce_umin_short, reduce_umax_int, reduce_umin_int, reduce_umax_long, reduce_umin_long, reduce_smax_char, reduce_smin_char, reduce_smax_short, reduce_smin_short, and 12 more.

## Important APIs/data structures
- Function definitions in the file: reduce_umax_char, reduce_umin_char, reduce_umax_short, reduce_umin_short, reduce_umax_int, reduce_umin_int, reduce_umax_long, reduce_umin_long, reduce_smax_char, reduce_smin_char, reduce_smax_short, reduce_smin_short, reduce_smax_int, reduce_smin_int, reduce_smax_long, reduce_smin_long, and 8 more.
- Preprocessor-generated API surface: MAX, MIN.
- Local macro definitions shaping semantics: MAX, MIN.
- GCC attributes used as part of the contract: optimize, Ofast.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_fmaxf, __builtin_fminf, __builtin_fmax, __builtin_fmin.

## Control flow
- Most effective control flow comes from macro expansion, keeping the wrapper small while steering GCC toward one vectorizer or instruction-selection path.
- Raw source flow-shaping constructs include 24 `for` loop(s), 24 `return` site(s).
- Final validation is delegated partly to scan directives such as \.REDUC_MAX, \.REDUC_MIN, \.REDUC_FMAX, \.REDUC_FMIN, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are reduce_umax_char, reduce_umin_char, reduce_umax_short, reduce_umin_short, reduce_umax_int, reduce_umin_int, reduce_umax_long, reduce_umin_long, reduce_smax_char, reduce_smin_char, reduce_smax_short, reduce_smin_short, and 12 more.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z14 -ftree-vectorize -fdump-tree-optimized -fno-trapping-math.
- Local macro definitions that shape the testcase: MAX, MIN.
- Attribute and ABI-sensitive behavior depends on GCC honoring: optimize, Ofast.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \.REDUC_MAX, \.REDUC_MIN, \.REDUC_FMAX, \.REDUC_FMIN, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Builtins like __builtin_fmaxf, __builtin_fminf, __builtin_fmax, __builtin_fmin connect the testcase to GCC front-end expansion rules and to hard failure reporting.
- Attribute handling is part of the integration surface through optimize, Ofast.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \.REDUC_MAX, \.REDUC_MIN, \.REDUC_FMAX, \.REDUC_FMIN while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z14 -ftree-vectorize -fdump-tree-optimized -fno-trapping-math.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "\.REDUC_MAX" 10 "optimized" } } */, /* { dg-final { scan-tree-dump-times "\.REDUC_MIN" 10 "optimized" } } */, /* { dg-final { scan-tree-dump-times "\.REDUC_FMAX" 2 "optimized" } } */, /* { dg-final { scan-tree-dump-times "\.REDUC_FMIN" 2 "optimized" } } */.
