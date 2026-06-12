# Research: sources/gcc/gcc/testsuite/gcc.target/s390/md/setmem_long-1.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `setmem_long-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/md`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Machine description pattern tests. Its main purpose is to lock down the `setmem` long-string lowering path. The concrete callable surface in this file is `test`, `test2`, `init_buf`, `validate_buf`, `main`. Scenario-shaping options include `-mmvcle -dP -save-temps`.

## Important APIs/data structures
Defined entry points include `test`, `test2`, `init_buf`, `validate_buf`, `main`. File-scope objects or declarations include `LEN`. The builtin surface is `__builtin_memset`, `__builtin_abort`. Supporting local macros include `LEN`. GCC attributes participating in semantics include `noinline`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 2 `for` loop(s), 3 `if` condition(s). Named functions participating directly are `test`, `test2`, `init_buf`, `validate_buf`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `c"?:16:.*{[*]setmem_long_?3?1?z?`, `c"?:22:.*{[*]setmem_long_and_?3?1?z?`.

## Dependencies
DejaGNU drives it with mode `compile`, `run target s390_useable_hw`. Compiler-option dependencies include `-mmvcle -dP -save-temps`. Conditional skip or XFAIL filters include `"" *-*-* "-march=z9*" "-O0" ""`, `"" *-*-* "*" "-O*"`. It also depends on GCC correctly parsing attributes such as `noinline`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `c"?:16:.*{[*]setmem_long_?3?1?z?`, `c"?:22:.*{[*]setmem_long_and_?3?1?z?`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_memset`, `__builtin_abort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline` is part of the integration surface. The machine-description cases are effectively contracts for named backend patterns, so even small RTL splitting changes can affect them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`, `run target s390_useable_hw`. Compiler options: `-mmvcle -dP -save-temps`. Final checks: `scan-assembler-times c"?:16:.* [*]setmem_long_?3?1?z? 1`, `scan-assembler-times c"?:22:.* [*]setmem_long_and_?3?1?z? 1`. Assembler or dump expectations mention `c"?:16:.*{[*]setmem_long_?3?1?z?`, `c"?:22:.*{[*]setmem_long_and_?3?1?z?`.
