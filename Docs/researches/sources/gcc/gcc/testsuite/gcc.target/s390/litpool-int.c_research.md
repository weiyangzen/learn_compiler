# Research: sources/gcc/gcc/testsuite/gcc.target/s390/litpool-int.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `litpool-int.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Test that we do not generate useless LAs. Its main purpose is to lock down literal-pool placement and addressing constraints for immediate materialization. The concrete callable surface in this file is `b`. Scenario-shaping options include `-march=z10 -O1`.

## Important APIs/data structures
Defined entry points include `b`. File-scope objects or declarations include `a`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `b`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `(?n)\n\tla\t%r\d+,.+\(%r13\)\n`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-march=z10 -O1`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `(?n)\n\tla\t%r\d+,.+\(%r13\)\n`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-march=z10 -O1`. Final checks: `scan-assembler-not (?n)\n\tla\t%r\d+,.+\(%r13\)\n`. Assembler or dump expectations mention `(?n)\n\tla\t%r\d+,.+\(%r13\)\n`.
