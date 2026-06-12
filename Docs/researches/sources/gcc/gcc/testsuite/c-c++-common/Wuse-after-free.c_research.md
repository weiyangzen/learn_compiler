# Research: sources/gcc/gcc/testsuite/c-c++-common/Wuse-after-free.c

## Purpose
This file is a warning testcase for lifetime tracking after deallocation without relying solely on optimization. It models storage lifetime through `malloc`, `calloc`, `free`, `alloca`.

## Important APIs/Data Structures
- Functions defined: `nowarn_free(void *vp, struct List *lp)`, `nowarn_free_arg(void *p, void *q)`, `nowarn_free_extern(void)`, `nowarn_free_assign(void)`, `nowarn_double_free_suppressed(void *p)`, `warn_double_free_arg(void *p)`, `warn_double_free_extern(void)`, `warn_deref_after_free(int *p, int i)`.
- Key calls/builtins: `free`, `sink`, `alloca`, `calloc`, `malloc`.
- Important data structures/types: structs `List`; typedefs `size_t`.
- Macros: `EXTERN_C`.
- Pragmas: `GCC diagnostic push`, `GCC diagnostic ignored "-Wuse-after-free"`, `GCC diagnostic pop`.

## Control Flow
The executable surface is split across 12 function definition(s): `nowarn_free`, `nowarn_free_arg`, `nowarn_free_extern`, `nowarn_free_assign`, `nowarn_double_free_suppressed`, `warn_double_free_arg`. Control flow is intentionally compact and diagnostic-driven, with 4 branches, 2 loops.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `evp`, `evpa`, `ei`, `eq`, `ep`.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-O0 -Wall`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- The test is coupled to exact diagnostic wording; changes near `\\\-Wuse-after-free` can break the expectation even if the underlying warning remains semantically correct.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 167; function definitions: 12; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-O0 -Wall`.
- Expected diagnostic directives: 10 warnings, 6 messages, 1 bogus.
- Negative expectations: 1 `dg-bogus` guard(s), including `\\\-Wuse-after-free`.
