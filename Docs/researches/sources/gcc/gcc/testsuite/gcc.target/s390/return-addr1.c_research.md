# Research: sources/gcc/gcc/testsuite/gcc.target/s390/return-addr1.c

## Purpose
This file is a GCC testsuite runtime testcase named `return-addr1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as builtin_return_address(n) with n>0 has always been troublesome ... especially when the S/390 packed stack layout comes into play. Its main purpose is to lock down return-address builtins and frame/return-address recovery sequences. The concrete callable surface in this file is `__attribute__`, `main`. Scenario-shaping options include `-O3 -fno-optimize-sibling-calls -mbackchain -mpacked-stack -msoft-float`.

## Important APIs/data structures
Defined entry points include `__attribute__`, `main`. File-scope objects or declarations include `addr1`. The builtin surface is `__builtin_return_address`. GCC attributes participating in semantics include `noinline`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 1 `if` condition(s), 1 `return` site(s). Named functions participating directly are `__attribute__`, `main`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O3 -fno-optimize-sibling-calls -mbackchain -mpacked-stack -msoft-float`. It also depends on GCC correctly parsing attributes such as `noinline`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_return_address` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline` is part of the integration surface.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `run`. Compiler options: `-O3 -fno-optimize-sibling-calls -mbackchain -mpacked-stack -msoft-float`.
