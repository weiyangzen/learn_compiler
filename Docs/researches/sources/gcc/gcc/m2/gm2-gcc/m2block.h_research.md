# Research: sources/gcc/gcc/m2/gm2-gcc/m2block.h

## Purpose
`m2block.h` provides the C/C++ declaration layer for the GM2 binding-level and statement-list manager. It mirrors most of `m2block.cc` for use by other GCC bridge translation units.

## Important APIs/Data Structures
- Scope APIs: `m2block_pushFunctionScope`, `m2block_popFunctionScope`, `m2block_pushGlobalScope`, `m2block_popGlobalScope`, `m2block_toplevel`, `m2block_init`.
- Declaration and global-context APIs: `m2block_pushDecl`, `m2block_includeDecl`, `m2block_GetGlobals`, `m2block_GetGlobalContext`.
- Statement APIs: `m2block_begin_statement_list`, `m2block_push_statement_list`, `m2block_pop_statement_list`, `m2block_cur_stmt_list`, `m2block_cur_stmt_list_addr`, `m2block_add_stmt`, `m2block_addStmtNote`, `m2block_removeStmtNote`.
- Retention/finalization: `m2block_RememberType`, `m2block_RememberConstant`, `m2block_finishFunctionDecl`, `m2block_finishFunctionCode`, `m2block_finishGlobals`.

## Control Flow
No behavior is implemented here. The declarations reflect the same lifecycle encoded in `m2block.cc`: initialize, enter scopes, accumulate declarations/statements, finalize function/global trees, and retain GC roots.

## Dependencies
- Depends on GCC `tree`, `location_t`, and `<stdbool.h>`.
- Must be included after GCC type declarations are available, usually through `gcc-consolidation.h`.

## Integration Points
- Shared by bridge files that need to push declarations or emit statements into the current GM2/GCC scope.
- Exposes a few C-only helpers not present in the Modula-2 definition surface, such as `m2block_cur_stmt_list_addr` and `m2block_finishGlobals`.

## Risks
- Header/API drift from `m2block.cc` would break bridge compilation or silently misdeclare functions.
- Some helpers expose internal state directly, increasing coupling among bridge files.

## Test/Build Signals
- Successful compilation of dependent bridge units is the main signal.
- There are no local tests; validation comes from code generation and scope-sensitive end-to-end compiler behavior.
