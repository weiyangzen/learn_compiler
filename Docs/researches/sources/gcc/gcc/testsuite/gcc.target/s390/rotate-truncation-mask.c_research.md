# Research: sources/gcc/gcc/testsuite/gcc.target/s390/rotate-truncation-mask.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `rotate-truncation-mask.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Check that we do not use (64 - sh) for rotating. Its main purpose is to lock down rotate-plus-truncate mask folding. The concrete callable surface in this file is `rotr`. Scenario-shaping options include `-O1 -m64`.

## Important APIs/data structures
Defined entry points include `rotr`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `return` site(s). Named functions participating directly are `rotr`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `lcr\t%r.+,%r.+`, `lhi\t%r.+,64`, `sr\t%r.+,%r.+`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O1 -m64`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `lcr\t%r.+,%r.+`, `lhi\t%r.+,64`, `sr\t%r.+,%r.+`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Compiler options: `-O1 -m64`. Final checks: `scan-assembler "lcr\t%r.+,%r.+"`, `scan-assembler-not "lhi\t%r.+,64"`, `scan-assembler-not "sr\t%r.+,%r.+"`. Assembler or dump expectations mention `lcr\t%r.+,%r.+`, `lhi\t%r.+,64`, `sr\t%r.+,%r.+`.
