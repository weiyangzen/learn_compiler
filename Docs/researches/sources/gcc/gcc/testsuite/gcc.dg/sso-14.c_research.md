# Research: sources/gcc/gcc/testsuite/gcc.dg/sso-14.c

## Purpose
PR c/100920. Exercises scalar_storage_order attribute semantics, diagnostics, and layout-sensitive code generation.

## Important APIs/Data Structures
Defined functions: main. Named aggregates struct s_1, struct s_2, struct s12, union u12; typedefs t_1, t_2, t_s12, t_u12. Key compiler/runtime entry points include __builtin_alloca. Headers pulled in: stddef.h, stdlib.h, string.h. Relevant file-scope state includes typedef struct s_1 t_1; typedef struct s_2 t_2; typedef struct s12 t_s12; typedef union u12 t_u12.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 1 conditional checks.

## Dependencies
Direct textual dependencies are stddef.h, stdlib.h, string.h.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Reverse storage-order support is brittle because type compatibility, address-taking rules, and byte layout all need to agree across passes.

## Test/Build Signals
dg-do expects `compile`.
