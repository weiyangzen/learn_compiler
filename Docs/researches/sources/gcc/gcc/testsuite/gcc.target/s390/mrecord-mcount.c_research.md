# Research: sources/gcc/gcc/testsuite/gcc.target/s390/mrecord-mcount.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `mrecord-mcount.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down function-entry instrumentation switches such as `mcount`, `fentry`, and related profile hooks. The concrete callable surface in this file is `profileme`. Scenario-shaping options include `-pg -mrecord-mcount`.

## Important APIs/data structures
Defined entry points include `profileme`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `profileme`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `.section __mcount_loc, \`, `.long 1b`, `.quad 1b`, `.previous`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-pg -mrecord-mcount`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `.section __mcount_loc, \`, `.long 1b`, `.quad 1b`, `.previous`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-pg -mrecord-mcount`. Final checks: `scan-assembler ".section __mcount_loc, \"a\",@progbits"`, `scan-assembler ".long 1b" target ! lp64`, `scan-assembler ".quad 1b" target lp64`, `scan-assembler ".previous"`. Assembler or dump expectations mention `.section __mcount_loc, \`, `.long 1b`, `.quad 1b`, `.previous`.
