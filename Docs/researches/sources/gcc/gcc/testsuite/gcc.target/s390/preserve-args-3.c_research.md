# Research: sources/gcc/gcc/testsuite/gcc.target/s390/preserve-args-3.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `preserve-args-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Functional tests for the -mpreserve-args cmdline option. Its main purpose is to lock down the reduced regression case kept for `preserve-args-3` so the original GCC bug does not reappear. The concrete callable surface in this file is `foo`. Scenario-shaping options include `-O3 -march=z900 -mpreserve-args`.

## Important APIs/data structures
Defined entry points include `foo`. Included headers contributing declarations or target intrinsics are `<stdarg.h>`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `return` site(s). Named functions participating directly are `foo`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `stmg\t%r2,%r15,\[0-9\]*\\(%r15\\)`, `stm\t%r2,%r15,\[0-9\]*\\(%r15\\)`, `std\t%f0,\[0-9\]*\\(%r15\\)`, `std\t%f2,\[0-9\]*\\(%r15\\)`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -march=z900 -mpreserve-args`. Source-level include dependencies are `<stdarg.h>`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `stmg\t%r2,%r15,\[0-9\]*\\(%r15\\)`, `stm\t%r2,%r15,\[0-9\]*\\(%r15\\)`, `std\t%f0,\[0-9\]*\\(%r15\\)`, `std\t%f2,\[0-9\]*\\(%r15\\)`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. As a reduced PR reproducer, the file can become stale if the bug is fixed by changing code shape rather than semantics; the testcase then needs careful retuning instead of blind updates.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -march=z900 -mpreserve-args`. Final checks: `scan-assembler "stmg\t%r2,%r15,\[0-9\]*\\(%r15\\)" target lp64`, `scan-assembler "stm\t%r2,%r15,\[0-9\]*\\(%r15\\)" target ! lp64`, `scan-assembler "std\t%f0,\[0-9\]*\\(%r15\\)"`, `scan-assembler "std\t%f2,\[0-9\]*\\(%r15\\)"`. Assembler or dump expectations mention `stmg\t%r2,%r15,\[0-9\]*\\(%r15\\)`, `stm\t%r2,%r15,\[0-9\]*\\(%r15\\)`, `std\t%f0,\[0-9\]*\\(%r15\\)`, `std\t%f2,\[0-9\]*\\(%r15\\)`.
