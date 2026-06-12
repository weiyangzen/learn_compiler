# Research: sources/gcc/gcc/m2/gm2-gcc/m2block.cc

## Purpose
`m2block.cc` manages GCC binding levels, declaration chains, statement lists, label scopes, and global GC roots for the GM2 front end. It is the primary scope-to-GCC-tree adapter for functions, global declarations, constants, and types.

## Important APIs/Data Structures
- Core local structure: `binding_level`, holding `fndecl`, declaration chain, context, nested-stack links, statement-list stack, global constants/types/init-functions, deferred `DECL_EXPR`s, labels, and a push count.
- Global state: `current_binding_level`, `global_binding_level`, `head_binding_level`, `pending_location`, and `pending_statement`.
- Public operations include scope management (`m2block_pushFunctionScope`, `m2block_popFunctionScope`, `m2block_pushGlobalScope`, `m2block_popGlobalScope`), declaration handling (`m2block_pushDecl`, `m2block_includeDecl`, `m2block_addDeclExpr`), statement-list handling (`m2block_begin_statement_list`, `m2block_push_statement_list`, `m2block_pop_statement_list`, `m2block_add_stmt`, `m2block_addStmtNote`), and GC-root retention (`m2block_RememberType`, `m2block_RememberConstant`, `m2block_RememberInitModuleFunction`).

## Control Flow
Initialization starts in `m2block_init`, which creates a global binding level backed by a translation-unit decl. Scope entry uses `findLevel` plus push routines to place either global or function-specific binding levels on a stack, with duplicate-push counting for repeated re-entry. During declaration building, `m2block_pushDecl` and `m2block_addDeclExpr` accumulate declarations and deferred decl expressions. During statement generation, active statement lists are pushed/popped from `m2_statements`, and `m2block_addStmtNote` plus `flush_pending_note` inject empty statements when `-fm2g`-style statement notes require source-location markers. Function finalization is split: `m2block_finishFunctionDecl` constructs or extends the `BIND_EXPR` and `BLOCK`, then `m2block_finishFunctionCode` appends deferred decl expressions, labels, and actual statements before the binding level can be popped.

## Dependencies
- Includes `gcc-consolidation.h` plus GM2 helpers `m2assert.h`, `m2decl.h`, `m2options.h`, `m2tree.h`, `m2treelib.h`, and `m2pp.h`.
- Uses GCC GC annotations (`GTY`), tree constructors, statement-list iterators, translation-unit declarations, and block/bind expression nodes.

## Integration Points
- Declaration emission code uses it to place GCC decls into the right lexical context.
- Statement/codegen helpers rely on it for active statement-list addresses and statement insertion.
- Builtins and type construction depend on its global-scope retention APIs to keep constants and types alive across garbage collection.

## Risks
- The module keeps substantial mutable global state, so reentrancy is effectively unsupported.
- Scope push/pop symmetry is critical; assertions catch some misuse but logic errors can still leak declarations or labels into the wrong scope.
- Global-root retention lists can grow throughout compilation, so missed deduplication or incorrect retention policy could increase memory pressure.
- Pending statement-note logic is option-sensitive and easy to break if source-location behavior changes.

## Test/Build Signals
- Build signals include successful GCC tree construction and GTY/gengtype integration via `gt-m2-m2block.h`.
- High-value regression tests should exercise nested scopes, repeated scope pushes, declaration ordering, label reuse, and statement-location note emission.
- Misbehavior typically shows up in malformed GCC trees or misplaced declarations during later compilation stages.
