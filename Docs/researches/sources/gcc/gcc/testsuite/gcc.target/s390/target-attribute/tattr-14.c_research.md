# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-14.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `tattr-14.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Functional tests for the "target" attribute and pragma. Its main purpose is to lock down interaction between `target(...)` attributes, `#pragma GCC target`, and the S/390 arch/tune option state. The concrete callable surface in this file is `p1`, `p0`, `target`. Scenario-shaping options include `-mno-small-exec`.

## Important APIs/data structures
Defined entry points include `p1`, `p0`, `target`. GCC attributes participating in semantics include `target`, `small`, `exec`, `no`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 4 `return` site(s). Named functions participating directly are `p1`, `p0`, `target`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tbras\t`.

## Dependencies
DejaGNU drives it with mode `compile`. Target gating depends on effective-target checks such as `target_attribute`. Compiler-option dependencies include `-mno-small-exec`. It also depends on GCC correctly parsing attributes such as `target`, `small`, `exec`, `no`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tbras\t`, which ties the test directly to S/390 lowering details. Attribute handling through `target`, `small`, `exec`, `no` is part of the integration surface. These cases integrate especially tightly with option-state management because each function body is meant to observe the arch/tune or packed-stack state selected by the nearest pragma or attribute.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. The option-state tests are vulnerable to any change in pragma stacking, attribute override precedence, or debug output used by the scan directives.

## Test/build signals
Mode: `compile`. Target gates: `target_attribute`. Compiler options: `-mno-small-exec`. Final checks: `scan-assembler-times "\tbras\t" 5`. Assembler or dump expectations mention `\tbras\t`.
