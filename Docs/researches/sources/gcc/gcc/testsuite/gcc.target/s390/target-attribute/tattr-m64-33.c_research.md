# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-33.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `tattr-m64-33.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute`. DejaGNU drives it as a `assemble` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down precedence between `target` attributes, `#pragma GCC target`, and default `-m64` s390 option state for `arch=` and related backend flags. The scenario is shaped by compiler options such as -save-temps -mdebug -m64 -march=arch11 -mtune=arch8 -mstack-size=4096 -mstack-guard=0 -mbranch-cost=2 -mwarn-framesize=0 -mhard-dfp -mno-backchain -mhard-float -mno-vx -mhtm -mpacked-stack -mno-small-exec -mzvector -mno-mvcle -mzarch -mwarn-dynamicstack. The visible callable surface is fn_default_start, fn_att_1, fn_att_1_default, fn_att_0, fn_att_0_default, fn_att_0_1, fn_att_1_0, fn_pragma_1, fn_pragma_1_default, fn_pragma_0, fn_pragma_0_default, fn_pragma_0_1, and 6 more.

## Important APIs/data structures
- Function definitions in the file: fn_default_start, fn_att_1, fn_att_1_default, fn_att_0, fn_att_0_default, fn_att_0_1, fn_att_1_0, fn_pragma_1, fn_pragma_1_default, fn_pragma_0, fn_pragma_0_default, fn_pragma_0_1, fn_pragma_1_0, fn_pragma_1_att_1, fn_pragma_0_att_1, fn_pragma_1_att_0, and 2 more.
- GCC attributes used as part of the contract: target, arch, arch11, arch8.
- Per-function target strings exercised directly in source: arch=arch11, arch=arch8, arch=arch8,arch=arch11, arch=arch11,arch=arch8.

## Control flow
- Control flow is mostly declarative: a sequence of empty functions is annotated by `target` attributes or `#pragma GCC target`, then DejaGNU scans the emitted debug-option notes to see which option value won.
- Stateful pragma scopes or option stacks appear through arch=arch11, arch=arch8.
- Final validation is delegated partly to scan directives such as fn:fn_default_start ar7, fn:fn_default_start tu4, fn:fn_default_start ss4096, fn:fn_default_start sg0, fn:fn_default_start bc2, fn:fn_default_start wf0, and 250 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are fn_default_start, fn_att_1, fn_att_1_default, fn_att_0, fn_att_0_default, fn_att_0_1, fn_att_1_0, fn_pragma_1, fn_pragma_1_default, fn_pragma_0, fn_pragma_0_default, fn_pragma_0_1, and 6 more.

## Dependencies
- DejaGNU action and target gating come from `dg-do assemble` with effective-target requirements target_attribute.
- In-source compiler-option dependencies: -save-temps -mdebug -m64 -march=arch11 -mtune=arch8 -mstack-size=4096 -mstack-guard=0 -mbranch-cost=2 -mwarn-framesize=0 -mhard-dfp -mno-backchain -mhard-float -mno-vx -mhtm -mpacked-stack -mno-small-exec -mzvector -mno-mvcle -mzarch -mwarn-dynamicstack.
- Attribute and ABI-sensitive behavior depends on GCC honoring: target, arch, arch11, arch8.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially fn:fn_default_start ar7, fn:fn_default_start tu4, fn:fn_default_start ss4096, fn:fn_default_start sg0, fn:fn_default_start bc2, fn:fn_default_start wf0, fn:fn_default_start hd1, fn:fn_default_start ba0, and 248 more, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through target, arch, arch11, arch8.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit fn:fn_default_start ar7, fn:fn_default_start tu4, fn:fn_default_start ss4096, fn:fn_default_start sg0, and 252 more while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.
- These tests are brittle against deliberate formatting changes in the emitted `-mdebug` option notes even when semantic option precedence remains correct.

## Test/build signals
- Primary harness mode: `dg-do assemble`.
- In-source build options: -save-temps -mdebug -m64 -march=arch11 -mtune=arch8 -mstack-size=4096 -mstack-guard=0 -mbranch-cost=2 -mwarn-framesize=0 -mhard-dfp -mno-backchain -mhard-float -mno-vx -mhtm -mpacked-stack -mno-small-exec -mzvector -mno-mvcle -mzarch -mwarn-dynamicstack.
- Effective-target gating: target_attribute.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "fn:fn_default_start ar7" } } */, /* { dg-final { scan-assembler "fn:fn_default_start tu4" } } */, /* { dg-final { scan-assembler "fn:fn_default_start ss4096" } } */, /* { dg-final { scan-assembler "fn:fn_default_start sg0" } } */, /* { dg-final { scan-assembler "fn:fn_default_start bc2" } } */, /* { dg-final { scan-assembler "fn:fn_default_start wf0" } } */, and 250 more.
