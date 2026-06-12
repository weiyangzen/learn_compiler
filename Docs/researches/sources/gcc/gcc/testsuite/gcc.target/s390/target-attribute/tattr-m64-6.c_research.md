# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-6.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `tattr-m64-6.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute`. DejaGNU drives it as a `assemble` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down precedence and reset behavior for per-function `stack-size=` target options. The scenario is shaped by compiler options such as -save-temps -mdebug -m64 -march=z10 -mtune=z13 -mstack-size=2048 -mstack-guard=16 -mbranch-cost=1 -mwarn-framesize=512 -mno-hard-dfp -mbackchain -msoft-float -mno-vx -mno-htm -mno-packed-stack -msmall-exec -mno-zvector -mmvcle -mzarch -mno-warn-dynamicstack. The visible callable surface is fn_default_start, fn_att_0, fn_att_0_default, fn_att_1, fn_att_1_default, fn_att_1_0, fn_att_0_1, fn_pragma_0, fn_pragma_0_default, fn_pragma_1, fn_pragma_1_default, fn_pragma_1_0, and 6 more.

## Important APIs/data structures
- Function definitions in the file: fn_default_start, fn_att_0, fn_att_0_default, fn_att_1, fn_att_1_default, fn_att_1_0, fn_att_0_1, fn_pragma_0, fn_pragma_0_default, fn_pragma_1, fn_pragma_1_default, fn_pragma_1_0, fn_pragma_0_1, fn_pragma_0_att_0, fn_pragma_1_att_0, fn_pragma_0_att_1, and 2 more.
- GCC attributes used as part of the contract: target, stack, size.
- Per-function target strings exercised directly in source: stack-size=2048, stack-size=4096, stack-size=4096,stack-size=2048, stack-size=2048,stack-size=4096.

## Control flow
- Control flow is mostly declarative: a sequence of empty functions is annotated by `target` attributes or `#pragma GCC target`, then DejaGNU scans the emitted debug-option notes to see which option value won.
- Stateful pragma scopes or option stacks appear through stack-size=2048, stack-size=4096.
- Final validation is delegated partly to scan directives such as fn:fn_default_start ar4, fn:fn_default_start tu7, fn:fn_default_start ss2048, fn:fn_default_start sg16, fn:fn_default_start bc1, fn:fn_default_start wf512, and 250 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are fn_default_start, fn_att_0, fn_att_0_default, fn_att_1, fn_att_1_default, fn_att_1_0, fn_att_0_1, fn_pragma_0, fn_pragma_0_default, fn_pragma_1, fn_pragma_1_default, fn_pragma_1_0, and 6 more.

## Dependencies
- DejaGNU action and target gating come from `dg-do assemble` with effective-target requirements target_attribute.
- In-source compiler-option dependencies: -save-temps -mdebug -m64 -march=z10 -mtune=z13 -mstack-size=2048 -mstack-guard=16 -mbranch-cost=1 -mwarn-framesize=512 -mno-hard-dfp -mbackchain -msoft-float -mno-vx -mno-htm -mno-packed-stack -msmall-exec -mno-zvector -mmvcle -mzarch -mno-warn-dynamicstack.
- Attribute and ABI-sensitive behavior depends on GCC honoring: target, stack, size.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially fn:fn_default_start ar4, fn:fn_default_start tu7, fn:fn_default_start ss2048, fn:fn_default_start sg16, fn:fn_default_start bc1, fn:fn_default_start wf512, fn:fn_default_start hd0, fn:fn_default_start ba1, and 248 more, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through target, stack, size.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit fn:fn_default_start ar4, fn:fn_default_start tu7, fn:fn_default_start ss2048, fn:fn_default_start sg16, and 252 more while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.
- These tests are brittle against deliberate formatting changes in the emitted `-mdebug` option notes even when semantic option precedence remains correct.

## Test/build signals
- Primary harness mode: `dg-do assemble`.
- In-source build options: -save-temps -mdebug -m64 -march=z10 -mtune=z13 -mstack-size=2048 -mstack-guard=16 -mbranch-cost=1 -mwarn-framesize=512 -mno-hard-dfp -mbackchain -msoft-float -mno-vx -mno-htm -mno-packed-stack -msmall-exec -mno-zvector -mmvcle -mzarch -mno-warn-dynamicstack.
- Effective-target gating: target_attribute.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "fn:fn_default_start ar4" } } */, /* { dg-final { scan-assembler "fn:fn_default_start tu7" } } */, /* { dg-final { scan-assembler "fn:fn_default_start ss2048" } } */, /* { dg-final { scan-assembler "fn:fn_default_start sg16" } } */, /* { dg-final { scan-assembler "fn:fn_default_start bc1" } } */, /* { dg-final { scan-assembler "fn:fn_default_start wf512" } } */, and 250 more.
