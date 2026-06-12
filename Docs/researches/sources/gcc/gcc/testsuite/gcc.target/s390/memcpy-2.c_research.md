# Research: sources/gcc/gcc/testsuite/gcc.target/s390/memcpy-2.c

## Purpose
This file is a GCC testsuite runtime testcase named `memcpy-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Funtional memmov test. Its main purpose is to lock down string-operation lowering such as `memcpy`, `memset`, or `rawmemchr` pattern recognition. The concrete callable surface in this file is `compare_mem`, `init_mem`, `main`. Scenario-shaping options include `-O3`.

## Important APIs/data structures
Defined entry points include `compare_mem`, `init_mem`, `main`. File-scope objects or declarations include `MAX_LEN`. The builtin surface is `__builtin_abort`, `__builtin_memcpy`. Macro-generated API or testcase scaffolding comes from `MAX_LEN(8 * 1000)`, `MEMCPY_CHECK(DST, SRC, LEN)`, `MEMCPY_CHECK(gdst, gsrc, lens[t])`, `MEMCPY_CHECK(gdst, gsrc, 0)`, `MEMCPY_CHECK(gdst, gsrc, 1)`, `MEMCPY_CHECK(gdst, gsrc, 2)`, `MEMCPY_CHECK(gdst, gsrc, 3)`, `MEMCPY_CHECK(gdst, gsrc, 256)`, `MEMCPY_CHECK(gdst, gsrc, 257)`, `MEMCPY_CHECK(gdst, gsrc, 511)`, `MEMCPY_CHECK(gdst, gsrc, 512)`, `MEMCPY_CHECK(gdst, gsrc, 513)`, and 12 more. Supporting local macros include `MAX_LEN`, `X`, `MEMCPY_CHECK`. GCC attributes participating in semantics include `noinline`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Macro expansion through `MAX_LEN`, `MEMCPY_CHECK` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 4 `for` loop(s), 3 `if` condition(s), 1 `return` site(s). Named functions participating directly are `compare_mem`, `init_mem`, `main`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O3`. It also depends on GCC correctly parsing attributes such as `noinline`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_abort`, `__builtin_memcpy` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline` is part of the integration surface.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `run`. Compiler options: `-O3`.
