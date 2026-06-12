# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-arch-tune-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `tattr-arch-tune-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Functional tests for the "target" attribute and pragma. Its main purpose is to lock down interaction between `target(...)` attributes, `#pragma GCC target`, and the S/390 arch/tune option state. The concrete callable surface in this file is `fn_p0_1`, `target`, `fn_pa_1`, `fn_pt_1`, `fn_pat_1`, `fn_pta_1`. Scenario-shaping options include `-mdebug -march=z13`.

## Important APIs/data structures
Defined entry points include `fn_p0_1`, `target`, `fn_pa_1`, `fn_pt_1`, `fn_pat_1`, `fn_pta_1`. GCC attributes participating in semantics include `target`, `arch`, `zEC12`, `tune`, `z196`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `fn_p0_1`, `target`, `fn_pa_1`, `fn_pt_1`, `fn_pat_1`, `fn_pta_1`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `fn:fn_p0_1 ar7`, `fn:fn_p0_1 tu7`, `fn:fn_p0_2 ar6`, `fn:fn_p0_2 tu6`, `fn:fn_p0_3 ar7`, `fn:fn_p0_3 tu5`, `fn:fn_p0_4 ar6`, `fn:fn_p0_4 tu5`, and 42 more.

## Dependencies
DejaGNU drives it with mode `compile`. Target gating depends on effective-target checks such as `target_attribute`. Compiler-option dependencies include `-mdebug -march=z13`. It also depends on GCC correctly parsing attributes such as `target`, `arch`, `zEC12`, `tune`, `z196`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `fn:fn_p0_1 ar7`, `fn:fn_p0_1 tu7`, `fn:fn_p0_2 ar6`, `fn:fn_p0_2 tu6`, `fn:fn_p0_3 ar7`, `fn:fn_p0_3 tu5`, `fn:fn_p0_4 ar6`, `fn:fn_p0_4 tu5`, and 42 more, which ties the test directly to S/390 lowering details. Attribute handling through `target`, `arch`, `zEC12`, `tune`, `z196` is part of the integration surface. These cases integrate especially tightly with option-state management because each function body is meant to observe the arch/tune or packed-stack state selected by the nearest pragma or attribute.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. The option-state tests are vulnerable to any change in pragma stacking, attribute override precedence, or debug output used by the scan directives.

## Test/build signals
Target gates: `target_attribute`. Compiler options: `-mdebug -march=z13`. Final checks: `scan-assembler "fn:fn_p0_1 ar7"`, `scan-assembler "fn:fn_p0_1 tu7"`, `scan-assembler "fn:fn_p0_2 ar6"`, `scan-assembler "fn:fn_p0_2 tu6"`, `scan-assembler "fn:fn_p0_3 ar7"`, `scan-assembler "fn:fn_p0_3 tu5"`, `scan-assembler "fn:fn_p0_4 ar6"`, `scan-assembler "fn:fn_p0_4 tu5"`, and 42 more. Assembler or dump expectations mention `fn:fn_p0_1 ar7`, `fn:fn_p0_1 tu7`, `fn:fn_p0_2 ar6`, `fn:fn_p0_2 tu6`, `fn:fn_p0_3 ar7`, `fn:fn_p0_3 tu5`, `fn:fn_p0_4 ar6`, `fn:fn_p0_4 tu5`, `fn:fn_p0_5 ar6`, `fn:fn_p0_5 tu5`, and 40 more.
