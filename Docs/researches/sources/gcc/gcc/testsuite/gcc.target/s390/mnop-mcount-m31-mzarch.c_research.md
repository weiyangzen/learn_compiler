# Research: sources/gcc/gcc/testsuite/gcc.target/s390/mnop-mcount-m31-mzarch.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `mnop-mcount-m31-mzarch.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down function-entry instrumentation switches such as `mcount`, `fentry`, and related profile hooks. The concrete callable surface in this file is `profileme`. Scenario-shaping options include `-m31 -mzarch -pg -mnop-mcount`.

## Important APIs/data structures
Defined entry points include `profileme`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `profileme`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `NOPs for -mnop-mcount \\(7 halfwords\\)\n.*brcl\t0,0\n.*brcl\t0,0\n.*bcr\t0,0`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-m31 -mzarch -pg -mnop-mcount`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `NOPs for -mnop-mcount \\(7 halfwords\\)\n.*brcl\t0,0\n.*brcl\t0,0\n.*bcr\t0,0`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-m31 -mzarch -pg -mnop-mcount`. Final checks: `scan-assembler "NOPs for -mnop-mcount \\(7 halfwords\\)\n.*brcl\t0,0\n.*brcl\t0,0\n.*bcr\t0,0"`. Assembler or dump expectations mention `NOPs for -mnop-mcount \\(7 halfwords\\)\n.*brcl\t0,0\n.*brcl\t0,0\n.*bcr\t0,0`.
