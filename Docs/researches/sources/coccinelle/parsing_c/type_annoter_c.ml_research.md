# Research: sources/coccinelle/parsing_c/type_annoter_c.ml

## Purpose
`type_annoter_c.ml` performs side-effecting type annotation over `Ast_c` programs. It maintains scoped environments for variables, typedefs, struct/union definitions, enum constants, and macros, resolves types through local scopes and include caches, annotates expressions and declarations, and marks test expressions used in control conditions.

## Important APIs/data structures
- Environment model:
  - `type namedef = VarOrFunc | EnumConstant | TypeDef | StructUnionNameDef | Macro`
  - `type typedefs = { defs : (fullType * typedefs * int) StringMap.t }`
  - `type nameenv = { level; var_or_func; enum_constant; typedef; struct_union_name_def; macro }`
  - `type environment = nameenv list`
- Global environment refs:
  - `initial_env`
  - `_scoped_env`
- Lookup/addition helpers:
  - `lookup_var`, `lookup_typedef`, `lookup_structunion`, `lookup_macro`, `lookup_enum`
  - `add_binding`, `add_in_scope`, `do_in_new_scope`
  - `get_type_from_includes_cache`
- Type normalization/resolution:
  - `type_unfold_one_step`
  - `typedef_fix`
  - `unwrap_unfold_env`
  - `make_info_def_fix`, `make_info_fix`
- Main passes:
  - `annotater_expr_visitor_subpart`
  - `visit_toplevel`
  - `annotate_program2`
  - `annotate_test_expressions`
  - `annotate_program`

## Control flow
- The module initializes an environment stack seeded with a built-in `NULL` binding.
- During annotation, `_scoped_env` is mutated as scopes open/close (`Compound` statements, macro parameter scopes, function bodies).
- `visit_toplevel` builds a `Visitor_c` with custom hooks:
  - `kcppdirective` ingests includes and macros, optionally only growing the environment for included files to save work;
  - `kexpr` applies `annotater_expr_visitor_subpart`, which infers expression types from literals, identifiers, function calls, unary/binary operators, casts, field access, macros, and special forms;
  - `kdecl` registers typedefs and variables, fills `v_type_bis`, and visits initializers when needed;
  - `ktype` records struct/union names and enum constants;
  - `ktoplevel` creates function bindings, scopes parameters, and handles top-level `#define` type aliases.
- `typedef_fix` and `type_unfold_one_step` normalize/resolve named and struct types against the current environment, with include-cache fallback when a symbol is not already known.
- After the main annotation pass, `annotate_test_expressions` revisits the AST and marks condition-like expressions (`if`, `while`, logical operators, likely/unlikely wrappers) as `Test`.

## Dependencies
- Core AST/types: `Ast_c`, `Type_c`, `Lib_parsing_c` (`Lib` alias).
- Parsing/include cache: `Parse_c`, `Includes`, `Includes_cache` (`IC` alias).
- Traversal: `Visitor_c`.
- Global flags/logging/profiling: `Flag_parsing_c`, `Common`.
- Token annotations are touched indirectly when synthesized types are built via `Type_c`.

## Integration points
- This is the main semantic enrichment pass after parsing; downstream consumers can rely on `Ast_c` expression refs and declaration fields being populated with type info.
- Include processing is tightly integrated with `Includes_cache` so unknown typedefs/vars/fields can be fetched lazily from parsed include files.
- `test_parsing_c.ml` calls `annotate_program` in the `--type-c` action.
- `pretty_print_c` can print type info injected by this pass when debug flags are enabled.

## Risks
- The pass is stateful and side-effecting: `_scoped_env`, `_notyped_var`, and AST expression refs are mutated globally, so reentrancy and concurrency are poor.
- Several language features are only partially handled or explicitly logged as TODO (`auto`, `new/delete`, statement expressions, some macro forms, old-style functions).
- Type inference relies on heuristics and partial normalization; failures typically degrade to `Type_c.noTypeHere` with warnings rather than hard errors.
- Correctness depends on careful synchronization between scope level tracking and typedef-environment snapshots, especially for shadowed typedefs.

## Test/build signals
- `test_parsing_c.ml` exposes `--type-c`, which parses, annotates, and pretty-prints type information.
- Compilation ensures the visitor hooks and AST field accesses still match `Ast_c`, `Visitor_c`, and `Type_c`.
- The module includes profiling labels (`TAC.*`), indicating performance is a concern and can be observed during runtime instrumentation.
