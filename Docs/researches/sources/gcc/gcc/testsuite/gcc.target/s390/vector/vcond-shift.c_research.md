# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vcond-shift.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `vcond-shift.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector conditional selection and compare/mask lowering on mixed element types. The scenario is shaped by compiler options such as -O3 -march=z13 -mzarch. The visible callable surface is vesraf_div, vesrah_div, vesrab_div, vesraf_lt, vesrah_lt, vesrab_lt, vesraf_ge, vesrah_ge, vesrab_ge, vesrlf_lt, vesrlh_lt, vesrlb_lt, and 3 more.

## Important APIs/data structures
- Function definitions in the file: vesraf_div, vesrah_div, vesrab_div, vesraf_lt, vesrah_lt, vesrab_lt, vesraf_ge, vesrah_ge, vesrab_ge, vesrlf_lt, vesrlh_lt, vesrlb_lt, vesrlf_ge, vesrlh_ge, vesrlb_ge.
- Preprocessor-generated API surface: ITER.
- Local macro definitions shaping semantics: ITER.
- Builtins used for layout, classification, failure, or arithmetic probing: __builtin_assume_aligned.

## Control flow
- Most effective control flow comes from macro expansion, keeping the wrapper small while steering GCC toward one vectorizer or instruction-selection path.
- Raw source flow-shaping constructs include 15 `for` loop(s).
- Final validation is delegated partly to scan directives such as vesraf\t%v.?,%v.?,31, vesrah\t%v.?,%v.?,15, vesrab\t%v.?,%v.?,7, vzero\t*, vesrlf\t%v.?,%v.?,31, vesrlh\t%v.?,%v.?,15, and 1 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are vesraf_div, vesrah_div, vesrab_div, vesraf_lt, vesrah_lt, vesrab_lt, vesraf_ge, vesrah_ge, vesrab_ge, vesrlf_lt, vesrlh_lt, vesrlb_lt, and 3 more.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z13 -mzarch.
- Local macro definitions that shape the testcase: ITER.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vesraf\t%v.?,%v.?,31, vesrah\t%v.?,%v.?,15, vesrab\t%v.?,%v.?,7, vzero\t*, vesrlf\t%v.?,%v.?,31, vesrlh\t%v.?,%v.?,15, vesrlb\t%v.?,%v.?,7, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Builtins like __builtin_assume_aligned connect the testcase to GCC front-end expansion rules and to hard failure reporting.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vesraf\t%v.?,%v.?,31, vesrah\t%v.?,%v.?,15, vesrab\t%v.?,%v.?,7, vzero\t*, and 3 more while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -march=z13 -mzarch.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vesraf\t%v.?,%v.?,31" 4 } } */, /* { dg-final { scan-assembler-times "vesrah\t%v.?,%v.?,15" 4 } } */, /* { dg-final { scan-assembler-times "vesrab\t%v.?,%v.?,7" 4 } } */, /* { dg-final { scan-assembler-not "vzero\t*" } } */, /* { dg-final { scan-assembler-times "vesrlf\t%v.?,%v.?,31" 6 } } */, /* { dg-final { scan-assembler-times "vesrlh\t%v.?,%v.?,15" 6 } } */, and 1 more.
