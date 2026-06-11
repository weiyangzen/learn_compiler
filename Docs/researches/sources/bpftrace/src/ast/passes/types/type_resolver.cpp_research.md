# Research: sources/bpftrace/src/ast/passes/types/type_resolver.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/passes/types/type_resolver.cpp`
- Purpose: core type inference engine for bpftrace AST. It collects type constraints, resolves them with a worklist solver, reruns around comptime/AST transformations, then applies casts and final type checking.
- Important symbols:
  - Local tables: `VOID_RETURNING_FUNCS`, `SIMPLE_BUILTIN_TYPES`, `SIMPLE_CALL_TYPES`, `AGGREGATE_HINTS`.
  - `find_addrspace()`: maps `ProbeType` to kernel/user/none address space.
  - `TypeResolver`: stores `ResolvedTypes`, dependency graph, worklist, and fixed-point solving logic.
  - `TypeRuleCollector`: AST visitor that emits rules and seeds known types.
  - Helper functions: `get_binop_ptr`, `get_binop_int`, `get_binop_type`, `update_cast_expr`, `is_valid_assignment`.
  - Pass entrypoint: `CreateTypeResolverPass()`.
- Dependencies: tightly coupled to AST node classes, `SizedType`, BTF/type metadata, map metadata, named params, macro registry, fold/transform/checker passes, and probe metadata (`progtype`, `ProbeType`, structs/BTF lookup).
- Integration role:
  - Converts syntax and probe context into concrete `SizedType` assignments.
  - Encodes special rules for maps, aggregates, builtins, stack helpers, pointer arithmetic, introspection (`sizeof`, `typeof`, `offsetof`, `typeinfo`), and loop context structs.
  - Bridges multi-pass typing: `fold()` -> collect/solve -> `RunAstTransformer()` -> repeat if comptime/transform changed -> `RunCastCreator()` -> re-resolve -> `RunTypeChecker()`.
- Risks:
  - Map typing is split across synthetic `name__key`/`name__val` identifiers; misuse elsewhere can desynchronize map semantics.
  - `resolve()` recursively reruns when self-initialized maps stay unresolved; bounded indirectly by outer pass loop but still subtle.
  - `TypeResolver::resolve()` tolerates some differences (`sign_flexible`, addrspace quirks, ctx access) to avoid churn; those exceptions are correctness-sensitive.
  - `find_variable_scope()` assumes prior passes eliminated shadowing; missing scope is treated as `LOG(BUG)`.
  - Many behaviors are probe- and config-dependent, especially builtins like `ctx`, `args`, `retval`, stacks, and BTF function lookup.
- Study notes:
  - The real design unit is not “node gets a type” but “type variables plus rules”. `Node*`, scoped scratch vars, and synthetic map key/value names all participate equally.
  - The outer rerun loop exists because type-driven AST rewrites and comptime folding can create new facts that require another full solve.
