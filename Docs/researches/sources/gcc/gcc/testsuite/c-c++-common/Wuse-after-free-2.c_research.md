# Research: sources/gcc/gcc/testsuite/c-c++-common/Wuse-after-free-2.c

## Purpose
This file is a warning testcase for lifetime tracking after deallocation without relying solely on optimization. It models storage lifetime through `realloc`, `free`.

## Important APIs/Data Structures
- Functions defined: `nowarn_strcpy_memptr(struct Member *p)`, `nowarn_strlen_memptr(struct Member *p)`, `warn_strlen_memptr(struct Member *p)`, `warn_strlen_memarray(struct Member *p)`, `nowarn_realloc_success(void *p)`, `nowarn_realloc_equal(void *p, int *moved)`, `nowarn_realloc_unequal(void *p, int *moved)`, `warn_realloc_relational(void *p, int *rel)`.
- Key calls/builtins: `realloc`, `free`, `strlen`, `memcpy`, `strcpy`, `sink`.
- Important data structures/types: structs `Member`, `A`; typedefs `size_t`.
- Macros: `EXTERN_C`.

## Control Flow
The executable surface is split across 14 function definition(s): `nowarn_strcpy_memptr`, `nowarn_strlen_memptr`, `warn_strlen_memptr`, `warn_strlen_memarray`, `nowarn_realloc_success`, `nowarn_realloc_equal`. Control flow is intentionally compact and diagnostic-driven, with 5 branches, 19 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `evp`.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wall`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `-Wuse-after-free` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 169; function definitions: 14; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wall`.
- Expected diagnostic directives: 12 warnings, 5 messages, 1 bogus.
- Negative expectations: 1 `dg-bogus` guard(s), including `-Wuse-after-free`.
