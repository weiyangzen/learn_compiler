# Research: sources/gcc/gcc/testsuite/gcc.target/s390/memcpy-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `memcpy-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Make sure that short memcpy's with constant length are emitted without loop statements. Its main purpose is to lock down string-operation lowering such as `memcpy`, `memset`, or `rawmemchr` pattern recognition. The concrete callable surface in this file is `memcpy1`, `memcpy2`, `memcpy3`, `memcpy4`, `memcpy5`, `memcpy6`. Scenario-shaping options include `-O3 -mzarch`.

## Important APIs/data structures
Defined entry points include `memcpy1`, `memcpy2`, `memcpy3`, `memcpy4`, `memcpy5`, `memcpy6`. The builtin surface is `__builtin_memcpy`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 6 `return` site(s). Named functions participating directly are `memcpy1`, `memcpy2`, `memcpy3`, `memcpy4`, `memcpy5`, `memcpy6`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `la`, `mvc`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -mzarch`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `la`, `mvc`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_memcpy` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -mzarch`. Final checks: `scan-assembler-times "la" 2`, `scan-assembler-times "mvc" 11`. Assembler or dump expectations mention `la`, `mvc`.
