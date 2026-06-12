# Research: sources/gcc/gcc/testsuite/gcc.target/s390/md/atomic_compare_exchange-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `atomic_compare_exchange-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/md`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Machine description pattern tests. Its main purpose is to lock down machine-description coverage for `__atomic_compare_exchange_n` across S/390 operand sizes and operand forms. The concrete callable surface in this file is `main`.

## Important APIs/data structures
Defined entry points include `main`. The builtin surface is `__builtin_memset`. Macro-generated API or testcase scaffolding comes from `FN(SUFFIX)`, `FNS(SUFFIX)`. Supporting local macros include `TYPE`, `FN`, `FNS`. Included headers contributing declarations or target intrinsics are `<stdio.h>`, `"atomic_compare_exchange-1.inc"`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Macro expansion through `FN`, `FNS` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 1 `for` loop(s), 1 `return` site(s). Named functions participating directly are `main`.

## Dependencies
DejaGNU drives it with mode `compile`, `run target s390_useable_hw`. Source-level include dependencies are `<stdio.h>`, `"atomic_compare_exchange-1.inc"`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_memset` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Local fixture headers or fragments such as `"atomic_compare_exchange-1.inc"` tie it to sibling tests in the same directory. The machine-description cases are effectively contracts for named backend patterns, so even small RTL splitting changes can affect them.

## Risks
These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `compile`, `run target s390_useable_hw`.
