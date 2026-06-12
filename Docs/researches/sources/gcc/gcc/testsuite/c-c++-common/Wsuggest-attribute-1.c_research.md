# Research: sources/gcc/gcc/testsuite/c-c++-common/Wsuggest-attribute-1.c

## Purpose
This file is a warning testcase for suggesting function attributes from observable behavior. It uses `va_start`/`va_end` pairs to separate valid and invalid variadic setup patterns.

## Important APIs/Data Structures
- Functions defined: `do_printf(const char * const a0, ...)`, `do_scanf(const char * const a0, ...)`, `do_strftime(const char * const a0, struct tm * a1)`.
- Key calls/builtins: `__format__`, `va_start`, `va_end`, `__builtin_vprintf`, `__builtin_vscanf`, `__builtin_strftime`, `__builtin_puts`.
- Important data structures/types: structs `tm`.

## Control Flow
The executable surface is split across 3 function definition(s): `do_printf`, `do_scanf`, `do_strftime`. Control flow is mostly linear; the testcase relies on declaration shape and single-path execution more than runtime behavior.

## Dependencies
- Includes: `<stdarg.h>`.
- External/compiler dependencies: compiler builtins such as `__builtin_*` intrinsics.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wsuggest-attribute=format`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 36; function definitions: 3; includes: 1.
- `dg-do`: `compile { target { c || c++11`.
- `dg-options`: `-Wsuggest-attribute=format`.
- Expected diagnostic directives: none explicit; the testcase is checking successful compilation or the absence of diagnostics via `dg-bogus`/option control.
