# Research: sources/gcc/gcc/testsuite/gcc.target/s390/stackcheck1.c

## Purpose
This file is a GCC testsuite diagnostic compile testcase named `stackcheck1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as The automatically chosen stack guard value caused an ICE in that case. Its main purpose is to lock down legacy stack-check instrumentation on S/390. The concrete callable surface in this file is `foo`. Scenario-shaping options include `-O2 -mstack-size=4096`.

## Important APIs/data structures
Defined entry points include `foo`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `foo`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -mstack-size=4096`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -mstack-size=4096`.
