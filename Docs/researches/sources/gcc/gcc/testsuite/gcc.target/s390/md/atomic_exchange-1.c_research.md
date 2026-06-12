# Research: sources/gcc/gcc/testsuite/gcc.target/s390/md/atomic_exchange-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `atomic_exchange-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/md`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Machine description pattern tests. Its main purpose is to lock down machine-description coverage for `__atomic_exchange_n` on local and global storage. The concrete callable surface in this file is `ae_8_0`, `ae_8_1`, `ae_8_g_0`, `ae_8_g_1`, `ae_16_0`, `ae_16_1`, `ae_16_g_0`, `ae_16_g_1`, `ae_32_0`, `ae_32_1`, `ae_32_g_0`, `ae_32_g_1`, and 9 more. Scenario-shaping options include `-lpthread`.

## Important APIs/data structures
Defined entry points include `ae_8_0`, `ae_8_1`, `ae_8_g_0`, `ae_8_g_1`, `ae_16_0`, `ae_16_1`, `ae_16_g_0`, `ae_16_g_1`, `ae_32_0`, `ae_32_1`, `ae_32_g_0`, `ae_32_g_1`, `ae_64_0`, `ae_64_1`, and 7 more. File-scope objects or declarations include `g8`, `g16`, `g32`, `g64`, `g128`. The builtin surface is `__builtin_abort`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 1 `for` loop(s), 40 `if` condition(s), 21 `return` site(s). Named functions participating directly are `ae_8_0`, `ae_8_1`, `ae_8_g_0`, `ae_8_g_1`, `ae_16_0`, `ae_16_1`, `ae_16_g_0`, `ae_16_g_1`, `ae_32_0`, `ae_32_1`, `ae_32_g_0`, `ae_32_g_1`, `ae_64_0`, `ae_64_1`, and 7 more.

## Dependencies
DejaGNU drives it with mode `compile`, `run target s390_useable_hw`. Compiler-option dependencies include `-lpthread`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_abort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. The machine-description cases are effectively contracts for named backend patterns, so even small RTL splitting changes can affect them.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `compile`, `run target s390_useable_hw`. Compiler options: `-lpthread`.
