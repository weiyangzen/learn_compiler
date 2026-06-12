# Research: sources/gcc/gcc/testsuite/gcc.target/s390/ifcvt-one-insn-char.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `ifcvt-one-insn-char.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Check load on condition for global char. Its main purpose is to lock down if-conversion on S/390, especially whether compare-and-select idioms collapse to one or two target instructions. The concrete callable surface in this file is `foo`. Scenario-shaping options include `-O2 -march=z13 -mzarch`.

## Important APIs/data structures
Defined entry points include `foo`. File-scope objects or declarations include `g`. Included headers contributing declarations or target intrinsics are `<stdbool.h>`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `for` loop(s), 2 `if` condition(s), 1 `return` site(s). Named functions participating directly are `foo`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `locrnh\t%r.?,%r.?`.

## Dependencies
DejaGNU drives it with mode `compile target s390*-*-*`. Compiler-option dependencies include `-O2 -march=z13 -mzarch`. Source-level include dependencies are `<stdbool.h>`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `locrnh\t%r.?,%r.?`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target s390*-*-*`. Compiler options: `-O2 -march=z13 -mzarch`. Final checks: `scan-assembler "locrnh\t%r.?,%r.?"`. Assembler or dump expectations mention `locrnh\t%r.?,%r.?`.
