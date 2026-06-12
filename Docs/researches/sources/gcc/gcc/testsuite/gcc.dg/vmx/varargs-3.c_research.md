# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/varargs-3.c

## Purpose
This regression test validates repeated traversal of a `va_list` that carries mixed scalar and `vector float` values, and also checks forwarding that `va_list` into another helper.

## Important APIs/data structures
- Struct `n_a` groups `signed char`, `short`, `int`, `double`, and `vector float`.
- `varargsn_a` reads the same variadic payload twice by reinitializing `va_list`, then passes a fresh `va_list` to `varlistn_a`.
- Both functions validate the recovered fields with `check(...)`.

## Control flow
- `test()` calls `varargsn_a` with one fixed `signed char` plus scalar and vector variadic values.
- `varargsn_a` consumes the list into `r`, repeats the process into `s`, and then delegates to `varlistn_a`.
- Every recovered field is checked after each pass.

## Dependencies
- Depends on `harness.h` and `<stdarg.h>`.
- Relies on correct default promotions for `short` retrieval as `int` and correct vector extraction with `va_arg`.

## Integration points
- Covers a subtle area of ABI support: reinitializing and reusing `va_list` around vector arguments.
- Also checks helper-based list consumption rather than only direct local extraction.

## Risks
- It does not use `va_copy`; instead it restarts with `va_start`, so it does not cover copy semantics directly.
- The test is tied to one struct-like argument pattern.

## Test/build signals
- Runtime pass requires all repeated field checks in `varargsn_a` and `varlistn_a` to succeed.
