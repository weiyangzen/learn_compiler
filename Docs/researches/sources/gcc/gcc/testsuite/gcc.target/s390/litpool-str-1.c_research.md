# Research: sources/gcc/gcc/testsuite/gcc.target/s390/litpool-str-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `litpool-str-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Make sure strings are recognized as being accessible through larl. This requires the symbol ref alignment properly propagated to encode_section_info. Its main purpose is to lock down literal-pool placement and addressing constraints for immediate materialization. The concrete callable surface in this file is `bar`. Scenario-shaping options include `-march=z900 -O2 -fpic`.

## Important APIs/data structures
Defined entry points include `bar`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `bar`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `GOTOFF`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-march=z900 -O2 -fpic`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `GOTOFF`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-march=z900 -O2 -fpic`. Final checks: `scan-assembler-not "GOTOFF"`. Assembler or dump expectations mention `GOTOFF`.
