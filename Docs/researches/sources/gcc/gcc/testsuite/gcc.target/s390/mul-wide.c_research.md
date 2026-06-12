# Research: sources/gcc/gcc/testsuite/gcc.target/s390/mul-wide.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `mul-wide.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down wide multiply and signed-overflow instruction selection. The concrete callable surface in this file is `foo`. Scenario-shaping options include `-O2 -m64 -fdump-tree-optimized`.

## Important APIs/data structures
Defined entry points include `foo`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `return` site(s). Named functions participating directly are `foo`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `w\\*`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -m64 -fdump-tree-optimized`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `w\\*`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -m64 -fdump-tree-optimized`. Final checks: `scan-tree-dump " w\\* " "optimized"`. Assembler or dump expectations mention `w\\*`.
