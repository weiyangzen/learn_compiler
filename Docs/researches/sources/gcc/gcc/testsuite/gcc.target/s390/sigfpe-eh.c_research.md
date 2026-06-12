# Research: sources/gcc/gcc/testsuite/gcc.target/s390/sigfpe-eh.c

## Purpose
This file is a GCC testsuite compile-only testcase named `sigfpe-eh.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down interaction between S/390 floating-point exceptions and exception-handling code generation. The concrete callable surface in this file is `h`. Scenario-shaping options include `-march=z196 -O2 -fexceptions -fnon-call-exceptions`.

## Important APIs/data structures
Defined entry points include `h`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `return` site(s). Named functions participating directly are `h`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-march=z196 -O2 -fexceptions -fnon-call-exceptions`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-march=z196 -O2 -fexceptions -fnon-call-exceptions`.
