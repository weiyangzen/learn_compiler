# Research: sources/gcc/gcc/testsuite/gcc.target/s390/load-imm64-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `load-imm64-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Test that large 64-bit constants are loaded with llihf + oilf when lgrl is not available. Its main purpose is to lock down 64-bit immediate materialization sequences on the S/390 backend. The concrete callable surface in this file is `magic`. Scenario-shaping options include `-O3 -march=z9-109`.

## Important APIs/data structures
Defined entry points include `magic`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `return` site(s). Named functions participating directly are `magic`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\n\tllihf\t`, `\n\toilf\t`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -march=z9-109`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\n\tllihf\t`, `\n\toilf\t`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -march=z9-109`. Final checks: `scan-assembler-times \n\tllihf\t 1 target lp64`, `scan-assembler-times \n\toilf\t 1 target lp64`. Assembler or dump expectations mention `\n\tllihf\t`, `\n\toilf\t`.
