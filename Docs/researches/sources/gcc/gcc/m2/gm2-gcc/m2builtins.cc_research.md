# Research: sources/gcc/gcc/m2/gm2-gcc/m2builtins.cc

## Purpose
`m2builtins.cc` builds and serves GM2’s view of GCC builtins, builtin-backed library functions, and floating-point type metadata. It registers prototypes, checks target/library availability, synthesizes call trees, and exposes constant/type-info queries to the rest of the front end.

## Important APIs/Data Structures
- Major local tables:
  - `builtin_function_entry list_of_builtins[]`, mapping names to prototype categories, GCC builtin codes, fallback library names, and cached function/return trees.
  - `builtin_type_info m2_type_info[]`, mapping identifiers like `radix`, `large`, and `IEC559` to return categories and handlers.
  - `builtin_macro_definition` vector `builtin_macros`, used for extra named builtins such as bit-count helpers and math predicate macros.
- Cached global trees include prototype fragments (`sizetype_endlink`, `ptr_endlink`, etc.) and commonly used builtin decl nodes like `gm2_alloca_node`, `gm2_memcpy_node`, and `gm2_huge_val_node`.
- Public APIs include `m2builtins_GetBuiltinConst`, `m2builtins_GetBuiltinConstType`, `m2builtins_GetBuiltinTypeInfoType`, `m2builtins_GetBuiltinTypeInfo`, `m2builtins_BuiltinExists`, `m2builtins_BuildBuiltinTree`, memory/string helpers, huge-value helpers, and `m2builtins_init`.

## Control Flow
Initialization is the dominant control path. `m2builtins_init` pushes global scope, builds reusable prototype fragments, constructs builtin function types, walks `list_of_builtins` through `create_function_prototype`, defines extra GCC/math builtins, caches frequently used builtin decls, then pops global scope. Query-time behavior splits into three families: constant lookup (`BITS_PER_*`, `UNITS_PER_WORD`), floating-point type-info evaluation through handler functions like `doradix`, `dolarge`, and `doiec559`, and call construction through `lookup_builtin_function`/`lookup_builtin_macro`, which consume the current parameter list from `m2statement`, build a function-address expression, emit the call tree, and clear statement parameter state. Specialized wrappers such as `DoBuiltinMemCopy` and `DoBuiltinAlloca` bypass name lookup and directly call cached decl nodes.

## Dependencies
- Includes `gcc-consolidation.h` and many GM2 bridge helpers: `m2block.h`, `m2convert.h`, `m2decl.h`, `m2expr.h`, `m2statement.h`, `m2tree.h`, `m2treelib.h`, `m2type.h`, `m2configure.h`.
- Depends heavily on GCC builtin codes, target hooks like `targetm.libc_has_function`, tree builders, and floating-point format metadata.

## Integration Points
- Semantic/codegen modules call it to decide whether builtin procedures exist on the target and to emit the corresponding GCC calls.
- Floating-point introspection functions support Modula-2 builtins that query radix, exponent limits, denorm support, and IEEE-related properties.
- `m2block` integration is important because builtin decls are registered in global scope and retained as normal GCC declarations.

## Risks
- The file is table-heavy and sensitive to GCC builtin enums, target hooks, and library availability semantics.
- Name matching accepts both builtin names and library fallback names, which is convenient but broadens the matching surface.
- Several type-info predicates are intentionally approximate or marked as `--fixme--`, especially around IEEE/ISO claims.
- Call generation mutates shared `m2statement` parameter state, so ordering bugs between expression builders could be hard to trace.

## Test/Build Signals
- Build signals include successful compilation against GCC builtin enums and generated GTY support via `gt-m2-m2builtins.h`.
- High-value regression tests should cover builtin availability on different targets, floating-point metadata queries, direct helper wrappers like `BuiltinMemCopy`, and failure behavior for unsupported names.
- End-to-end library/builtin lowering tests are more informative than isolated compile-only checks because target hooks affect behavior.
