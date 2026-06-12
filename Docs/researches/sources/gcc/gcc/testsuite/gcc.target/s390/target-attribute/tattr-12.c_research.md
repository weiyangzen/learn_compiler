# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-12.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `tattr-12.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Functional tests for the "target" attribute and pragma. Its main purpose is to lock down interaction between `target(...)` attributes, `#pragma GCC target`, and the S/390 arch/tune option state. The concrete callable surface in this file is `da`, `p1`, `p0`, `target`, `d`. Scenario-shaping options include `-O3 -march=z13 -mstack-guard=0 -mstack-size=512`.

## Important APIs/data structures
Defined entry points include `da`, `p1`, `p0`, `target`, `d`. GCC attributes participating in semantics include `target`, `stack`, `size`, `guard`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `da`, `p1`, `p0`, `target`, `d`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\ttmll\t%r15,256`, `\ttml\t%r15,384`, `\ttmll\t%r15,768`, `\ttml\t%r15,896`, `\ttmll\t%r15,1792`, `\ttml\t%r15,1920`, `\ttmll\t%r15,3840`, `\ttml\t%r15,3968`, and 2 more.

## Dependencies
DejaGNU drives it with mode `compile`. Target gating depends on effective-target checks such as `target_attribute`. Compiler-option dependencies include `-O3 -march=z13 -mstack-guard=0 -mstack-size=512`. It also depends on GCC correctly parsing attributes such as `target`, `stack`, `size`, `guard`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\ttmll\t%r15,256`, `\ttml\t%r15,384`, `\ttmll\t%r15,768`, `\ttml\t%r15,896`, `\ttmll\t%r15,1792`, `\ttml\t%r15,1920`, `\ttmll\t%r15,3840`, `\ttml\t%r15,3968`, and 2 more, which ties the test directly to S/390 lowering details. Attribute handling through `target`, `stack`, `size`, `guard` is part of the integration surface. These cases integrate especially tightly with option-state management because each function body is meant to observe the arch/tune or packed-stack state selected by the nearest pragma or attribute.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. The option-state tests are vulnerable to any change in pragma stacking, attribute override precedence, or debug output used by the scan directives.

## Test/build signals
Mode: `compile`. Target gates: `target_attribute`. Compiler options: `-O3 -march=z13 -mstack-guard=0 -mstack-size=512`. Final checks: `scan-assembler-times "\ttmll\t%r15,256" 2 target lp64`, `scan-assembler-times "\ttml\t%r15,384" 2 target ! lp64`, `scan-assembler-times "\ttmll\t%r15,768" 1 target lp64`, `scan-assembler-times "\ttml\t%r15,896" 1 target ! lp64`, `scan-assembler-times "\ttmll\t%r15,1792" 1 target lp64`, `scan-assembler-times "\ttml\t%r15,1920" 1 target ! lp64`, `scan-assembler-times "\ttmll\t%r15,3840" 1 target lp64`, `scan-assembler-times "\ttml\t%r15,3968" 1 target ! lp64`, and 2 more. Assembler or dump expectations mention `\ttmll\t%r15,256`, `\ttml\t%r15,384`, `\ttmll\t%r15,768`, `\ttml\t%r15,896`, `\ttmll\t%r15,1792`, `\ttml\t%r15,1920`, `\ttmll\t%r15,3840`, `\ttml\t%r15,3968`, `\ttmll\t%r15,7936`, `\ttml\t%r15,8064`.
