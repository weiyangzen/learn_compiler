# Research: sources/gcc/gcc/rust/checks/lints/rust-lint-unused-var.cc

## Purpose
Implements a GCC-tree-level unused-variable lint pass over generated declarations after Rust lowering/compilation has produced GCC `tree` nodes.

## Important APIs/data structures
- `UnusedVariables::Lint(Compile::Context&)` is the pass entry point.
- `starts_with_underscore(const char*)` normalizes names with namespace-like `:` separators and suppresses underscore-prefixed bindings.
- `check_decl(tree *t)` is the core predicate over `VAR_DECL`, `PARM_DECL`, and `CONST_DECL`.
- `unused_var_walk_fn(tree *t, int *, void *)` is a `walk_tree_without_duplicates` callback for function bodies.
- GCC macros and fields used include `TREE_CODE`, `DECL_NAME`, `IDENTIFIER_POINTER`, `TREE_USED`, `DECL_ARTIFICIAL`, `DECL_ARGUMENTS`, `DECL_SAVED_TREE`, and `DECL_CHAIN`.

## Control flow
- `Lint` first iterates `ctx.get_func_decls()`.
  - For each function decl, it walks formal parameters manually through `DECL_ARGUMENTS`.
  - It then traverses the saved function body tree with `walk_tree_without_duplicates`, calling `unused_var_walk_fn` on every node.
- After functions, it separately checks global variable declarations from `ctx.get_var_decls()` and constant decls from `ctx.get_const_decls()`.
- `check_decl` suppresses diagnostics for artificial decls, used decls, underscore-prefixed names, and the special `self` name. It chooses `OPT_Wunused_const_variable_` for constants and `OPT_Wunused_variable` otherwise.

## Dependencies
- `rust-lint-unused-var.h` for the public API.
- `rust-gcc.h` for GCC tree interfaces and walker helpers.
- `Compile::Context` to enumerate lowered declarations.

## Integration points
- Runs much later than the HIR-based unused passes: it operates on GCC trees rather than HIR.
- Uses the compile context’s accumulated function/global/const declarations, so it integrates with the code-generation/lowering pipeline rather than semantic HIR checking.
- Complements, rather than replaces, the HIR-based unused checker because it can catch tree-level locals and parameters after lowering.

## Risks
- The pass only reacts to `VAR_DECL` and `CONST_DECL` in the tree walker; parameter diagnostics rely on the separate manual loop.
- Name handling around `:` suggests lowered names can be qualified/mangled; if naming conventions change, underscore suppression may drift.
- It warns with `unused name %qE`, which is more generic than Rust-specific HIR diagnostics and may not align perfectly with user-facing language expectations.

## Test/build signals
- Strong regression anchors are the GCC warning options `OPT_Wunused_variable` and `OPT_Wunused_const_variable_`.
- Tests should include parameters, locals, globals, constants, artificial decls, underscore-prefixed names, and `self`.
- Since the pass uses `walk_tree_without_duplicates`, it should be resilient to repeated tree subgraphs; that is worth preserving in lowered-tree tests.
