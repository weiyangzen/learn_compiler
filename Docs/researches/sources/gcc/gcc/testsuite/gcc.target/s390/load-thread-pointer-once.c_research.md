# Research: sources/gcc/gcc/testsuite/gcc.target/s390/load-thread-pointer-once.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `load-thread-pointer-once.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down thread-pointer reads and whether GCC reloads the TLS base more than necessary. The concrete callable surface in this file is `bar`. Scenario-shaping options include `-O3`.

## Important APIs/data structures
Defined entry points include `bar`. File-scope objects or declarations include `foo`. The builtin surface is `__builtin_thread_pointer`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `return` site(s). Named functions participating directly are `bar`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\n\tear\t`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\n\tear\t`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_thread_pointer` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O3`. Final checks: `scan-assembler-times \n\tear\t 2 target lp64`, `scan-assembler-times \n\tear\t 1 target ! lp64`. Assembler or dump expectations mention `\n\tear\t`.
