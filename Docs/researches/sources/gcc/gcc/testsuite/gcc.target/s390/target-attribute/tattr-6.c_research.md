# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-6.c

## Purpose
This file is a GCC testsuite diagnostic compile testcase named `tattr-6.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Functional tests for the "target" attribute and pragma. Its main purpose is to lock down interaction between `target(...)` attributes, `#pragma GCC target`, and the S/390 arch/tune option state. The concrete callable surface in this file is `p1`, `p0`, `target`, `d`. Scenario-shaping options include `-mno-warn-dynamicstack`.

## Important APIs/data structures
Defined entry points include `p1`, `p0`, `target`, `d`. GCC attributes participating in semantics include `target`, `warn`, `dynamicstack`, `no`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `p1`, `p0`, `target`, `d`.

## Dependencies
DejaGNU drives it with mode `compile`. Target gating depends on effective-target checks such as `target_attribute`. Compiler-option dependencies include `-mno-warn-dynamicstack`. It also depends on GCC correctly parsing attributes such as `target`, `warn`, `dynamicstack`, `no`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Attribute handling through `target`, `warn`, `dynamicstack`, `no` is part of the integration surface. These cases integrate especially tightly with option-state management because each function body is meant to observe the arch/tune or packed-stack state selected by the nearest pragma or attribute.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. The option-state tests are vulnerable to any change in pragma stacking, attribute override precedence, or debug output used by the scan directives.

## Test/build signals
Mode: `compile`. Target gates: `target_attribute`. Compiler options: `-mno-warn-dynamicstack`.
