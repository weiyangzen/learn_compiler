# Research: sources/gcc/gcc/testsuite/c-c++-common/Wuse-after-free-4.c

## Purpose
This file is a warning testcase for lifetime tracking after deallocation without relying solely on optimization. It models storage lifetime through `free`.

## Important APIs/Data Structures
- Functions defined: `warn_double_free(void *p)`, `nowarn_cond_double_free(void *p, int c)`, `warn_call_after_free(void *p)`, `nowarn_cond_call_after_free(void *p, int c)`, `warn_return_after_free(void *p)`, `nowarn_cond_return_after_free(void *p, int c)`, `warn_relational_after_free(char *p, char *q[])`, `nowarn_cond_relational_after_free(char *p, char *q[], int c)`.
- Key calls/builtins: `free`, `sink`.
- Important data structures/types: structs `A`.
- Macros: `EXTERN_C`.

## Control Flow
The executable surface is split across 9 function definition(s): `warn_double_free`, `nowarn_cond_double_free`, `warn_call_after_free`, `nowarn_cond_call_after_free`, `warn_return_after_free`, `nowarn_cond_return_after_free`. Control flow is intentionally compact and diagnostic-driven, with 5 branches, 3 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-O0 -Wall -Wuse-after-free=1`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `pointer 'p' used` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 102; function definitions: 9; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-O0 -Wall -Wuse-after-free=1`.
- Expected diagnostic directives: 7 warnings.
