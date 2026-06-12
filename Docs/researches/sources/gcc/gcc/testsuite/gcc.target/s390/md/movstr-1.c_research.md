# Research: sources/gcc/gcc/testsuite/gcc.target/s390/md/movstr-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `movstr-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/md`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Machine description pattern tests. Its main purpose is to lock down the `movstr` pattern and whether small copies use the dedicated string-move path. The concrete callable surface in this file is `test`. Scenario-shaping options include `-dP`.

## Important APIs/data structures
Defined entry points include `test`. The builtin surface is `__builtin_stpcpy`. GCC attributes participating in semantics include `noinline`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `test`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `{[*]movstr`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-dP`. It also depends on GCC correctly parsing attributes such as `noinline`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `{[*]movstr`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_stpcpy` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline` is part of the integration surface. The machine-description cases are effectively contracts for named backend patterns, so even small RTL splitting changes can affect them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-dP`. Final checks: `scan-assembler-times [*]movstr | vec_vfenesv16qi 1`. Assembler or dump expectations mention `{[*]movstr`.
