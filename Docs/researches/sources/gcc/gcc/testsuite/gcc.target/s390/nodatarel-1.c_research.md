# Research: sources/gcc/gcc/testsuite/gcc.target/s390/nodatarel-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `nodatarel-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Test -mno-pic-data-is-text-relative option. No relative addressing of elements in .data and .bss are allowed with that option. Its main purpose is to lock down code generation when data-relative addressing is disabled. The concrete callable surface in this file is `__attribute__`, `bar`, `mymemcpy`, `callfoo`, `fooptr`. Scenario-shaping options include `-O3 -fno-optimize-sibling-calls -fpic -mno-pic-data-is-text-relative -march=z10 -mtune=z9-109 -mzarch`.

## Important APIs/data structures
Defined entry points include `__attribute__`, `bar`, `mymemcpy`, `callfoo`, `fooptr`. File-scope objects or declarations include `a`. The builtin surface is `__builtin_memcpy`. GCC attributes participating in semantics include `noinline`, `noclone`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 3 `return` site(s). Named functions participating directly are `__attribute__`, `bar`, `mymemcpy`, `callfoo`, `fooptr`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\\.LANCHOR\\d+@GOTENT`, `exrl`, `foo@PLT`, `foo@GOTENT`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -fno-optimize-sibling-calls -fpic -mno-pic-data-is-text-relative -march=z10 -mtune=z9-109 -mzarch`. It also depends on GCC correctly parsing attributes such as `noinline`, `noclone`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\\.LANCHOR\\d+@GOTENT`, `exrl`, `foo@PLT`, `foo@GOTENT`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_memcpy` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline`, `noclone` is part of the integration surface.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -fno-optimize-sibling-calls -fpic -mno-pic-data-is-text-relative -march=z10 -mtune=z9-109 -mzarch`. Final checks: `scan-assembler-times "\\.LANCHOR\\d+@GOTENT" 2`, `scan-assembler "exrl"`, `scan-assembler-times "foo@PLT" 1`, `scan-assembler-times "foo@GOTENT" 1`. Assembler or dump expectations mention `\\.LANCHOR\\d+@GOTENT`, `exrl`, `foo@PLT`, `foo@GOTENT`.
