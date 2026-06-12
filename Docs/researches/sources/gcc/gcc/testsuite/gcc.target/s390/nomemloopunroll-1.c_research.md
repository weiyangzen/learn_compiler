# Research: sources/gcc/gcc/testsuite/gcc.target/s390/nomemloopunroll-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `nomemloopunroll-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as 2x mvc. Its main purpose is to lock down suppression of loop unrolling in memory loops that the backend wants to keep canonical. The concrete callable surface in this file is `foo`, `bar`, `baz`. Scenario-shaping options include `-O3 -funroll-loops -march=z13`.

## Important APIs/data structures
Defined entry points include `foo`, `bar`, `baz`. The builtin surface is `__builtin_memset`, `__builtin_memcpy`, `__builtin_memcmp`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 2 `return` site(s). Named functions participating directly are `foo`, `bar`, `baz`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\\\smvc\\\s`, `\\\sclc\\\s`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -funroll-loops -march=z13`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\\\smvc\\\s`, `\\\sclc\\\s`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_memset`, `__builtin_memcpy`, `__builtin_memcmp` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -funroll-loops -march=z13`. Final checks: `scan-assembler-times "\\\smvc\\\s" 4`, `scan-assembler-times "\\\sclc\\\s" 2`. Assembler or dump expectations mention `\\\smvc\\\s`, `\\\sclc\\\s`.
