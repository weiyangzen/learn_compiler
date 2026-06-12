# Research: sources/gcc/gcc/testsuite/c-c++-common/Wuse-after-free-3.c

## Purpose
This file is a warning testcase for lifetime tracking after deallocation without relying solely on optimization. It models storage lifetime through `malloc`, `realloc`, `free`. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `nowarn_list_free(struct List *lp)`, `nowarn_list_free_list(List *head)`, `warn_list_free_list(List *head)`.
- Key calls/builtins: `list_free`, `sink`, `A`, `list_realloc`, `__attribute__`, `malloc`, `free`, `realloc`.
- Important data structures/types: structs `List`; typedefs `size_t`, `next`.
- Macros: `EXTERN_C`, `A`.

## Control Flow
The executable surface is split across 3 function definition(s): `nowarn_list_free`, `nowarn_list_free_list`, `warn_list_free_list`. Control flow is intentionally compact and diagnostic-driven, with 3 branches, 2 loops.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `list_free`, `list_realloc`, `A`, `ei`, `elpa`.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-O0 -Wall`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `\\\[-Wuse-after-free` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 83; function definitions: 3; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-O0 -Wall`.
- Expected diagnostic directives: 1 warnings, 1 messages.
