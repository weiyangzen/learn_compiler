# Research: sources/gcc/gcc/testsuite/gcc.target/s390/nolrl-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `nolrl-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Make sure the compiler does not try to use a relative long instruction to load the string since it might not meet the alignment requirements of the instruction. Its main purpose is to lock down code generation when load-relative-long instructions are intentionally unavailable. The concrete callable surface in this file is `bar`. Scenario-shaping options include `-march=z10 -O3 -mzarch`.

## Important APIs/data structures
Defined entry points include `bar`. The builtin surface is `__builtin_memcpy`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `bar`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tlrl`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-march=z10 -O3 -mzarch`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tlrl`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_memcpy` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-march=z10 -O3 -mzarch`. Final checks: `scan-assembler-not "\tlrl"`. Assembler or dump expectations mention `\tlrl`.
