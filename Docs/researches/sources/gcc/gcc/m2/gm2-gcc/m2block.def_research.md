# Research: sources/gcc/gcc/m2/gm2-gcc/m2block.def

## Purpose
`m2block.def` is the Modula-2 declaration surface for the GCC binding-level manager implemented in `m2block.cc`. It exposes scope, declaration, statement-list, and GC-root operations to Modula-2 codegen-side modules.

## Important APIs/Data Structures
- Scope and context: `init`, `toplevel`, `pushGlobalScope`, `popGlobalScope`, `pushFunctionScope`, `popFunctionScope`.
- Declaration retention: `pushDecl`, `includeDecl`, `GetGlobals`, `GetGlobalContext`.
- Function completion: `finishFunctionDecl`, `finishFunctionCode`.
- Statement support: `begin_statement_list`, `push_statement_list`, `pop_statement_list`, `addStmtNote`, `removeStmtNote`.
- GC/lifetime roots: `global_constant`, `RememberConstant`, `RememberType`, `RememberInitModuleFunction`, `DumpGlobalConstants`.

## Control Flow
The declared API implies a straightforward lifecycle:
1. Call `init` once to create global state.
2. Enter global or function scopes.
3. Push declarations and statement lists while generating code.
4. Finish declarations, then finish statements for each function.
5. Pop scopes and query global declarations or retained constants/types as needed.

## Dependencies
- Imports `gcctypes.location_t`, `gcctypes.tree`, and `CDataTypes.CharStar`.
- Backed by C code via `FOR "C"` and therefore tightly coupled to GCC tree semantics.

## Integration Points
- Used by declaration/codegen layers to translate semantic scopes into GCC blocks and `BIND_EXPR`s.
- Label and statement-list APIs make it a central utility for expression and statement emission.

## Risks
- The API is stateful and order-dependent; misuse of push/pop or finish routines will corrupt generated trees.
- Because the underlying implementation uses global mutable state, callers cannot assume thread safety or independent contexts.

## Test/Build Signals
- Interface must stay aligned with `m2block.cc` and `m2block.h`.
- Good regression tests cover scope nesting, function finalization, and global retention of constants/types.
