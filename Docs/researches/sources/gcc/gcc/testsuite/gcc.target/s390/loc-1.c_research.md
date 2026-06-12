# Research: sources/gcc/gcc/testsuite/gcc.target/s390/loc-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `loc-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Test load on condition patterns. Its main purpose is to lock down conditional-load instruction selection on S/390. The concrete callable surface in this file is `loc_r`, `loc_hi`. Scenario-shaping options include `-O3 -march=z13 -mzarch`.

## Important APIs/data structures
Defined entry points include `loc_r`, `loc_hi`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 2 `if` condition(s), 2 `return` site(s). Named functions participating directly are `loc_r`, `loc_hi`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tlocgrne\t%r2,%r4`, `\tlocrne\t%r2,%r4`, `\tlocghine\t%r2,-1`, `\tlochine\t%r2,-1`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -march=z13 -mzarch`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tlocgrne\t%r2,%r4`, `\tlocrne\t%r2,%r4`, `\tlocghine\t%r2,-1`, `\tlochine\t%r2,-1`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -march=z13 -mzarch`. Final checks: `scan-assembler "\tlocgrne\t%r2,%r4" target lp64`, `scan-assembler "\tlocrne\t%r2,%r4" target ! lp64`, `scan-assembler "\tlocghine\t%r2,-1" target lp64`, `scan-assembler "\tlochine\t%r2,-1" target ! lp64`. Assembler or dump expectations mention `\tlocgrne\t%r2,%r4`, `\tlocrne\t%r2,%r4`, `\tlocghine\t%r2,-1`, `\tlochine\t%r2,-1`.
