# Research: sources/gcc/gcc/testsuite/gcc.target/s390/section-anchors3.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `section-anchors3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Test corner case when LG from literal pool could be preferred to LARL. Its main purpose is to lock down section-anchor addressing and the backend's anchor placement choices. The concrete callable surface in this file is `a`. Scenario-shaping options include `-O3 -march=z13`.

## Important APIs/data structures
Defined entry points include `a`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `return` site(s). Named functions participating directly are `a`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\n\t\.quad\t\.LC`.

## Dependencies
DejaGNU drives it with mode `compile target lp64`. Compiler-option dependencies include `-O3 -march=z13`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\n\t\.quad\t\.LC`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target lp64`. Compiler options: `-O3 -march=z13`. Final checks: `scan-assembler-not \n\t\.quad\t\.LC`. Assembler or dump expectations mention `\n\t\.quad\t\.LC`.
