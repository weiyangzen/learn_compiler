# Research: sources/coccinelle/parsing_cocci/visitor_ast.ml

## Purpose
`visitor_ast.ml` is the generic traversal backbone for `Ast_cocci`. It provides two families of visitors: combiners for folding over trees and rebuilders for reconstructing trees with optional custom behavior at nearly every node category.

## Important APIs/data structures
- `type 'a combiner` stores traversal functions for identifiers, expressions, types, declarations, statements, top-level nodes, `anything`, and multiple dots containers.
- `combiner` is the configurable constructor for these folds.
- `type rebuilder` mirrors the combiner surface with `'a -> 'a` rebuild functions.
- `rebuilder` is the configurable constructor for rebuilding traversals.
- Supporting types include `cmcode`, `ccode`, `cmcodefn`, `cdonothingfn`, `rmcode`, `rcode`, `rmcodefn`, and `rdonothingfn`.

## Control flow
- `combiner` captures per-node override hooks, fills in defaults, and then defines one large mutually recursive traversal rooted in `all_functions`.
- Each recursive function computes default child traversals first and then gives the override hook a `k` continuation to modify or replace the behavior.
- Dots handling is centralized through `dotsfn`, which maps a default recursive visitor over the underlying list before applying any override.
- `rebuilder` follows the same structure but reconstructs wrapped AST nodes instead of accumulating fold results.
- The final `all_functions` record is returned so callers can invoke entry points like `combiner_top_level` or `rebuilder_statement`.

## Dependencies
- Depends on `Ast_cocci` and its wrapped/mcode representation.
- Serves as infrastructure for many other parsing modules, including `stmtlist.ml`, `strip_ast.ml`, and `unify_ast.ml`.

## Integration points
- This is foundational shared infrastructure for nearly every AST-level analysis or rewrite in `parsing_cocci`.
- The continuation-based override design lets downstream modules customize only the node kinds they care about while inheriting total traversal coverage.

## Risks
- The implementation is very large and constructor-sensitive; adding AST variants requires updating both combiner and rebuilder logic.
- Because hooks receive continuations, incorrect override composition can accidentally skip recursion or double-visit nodes.
- There is no explicit versioning of traversal coverage, so downstream custom visitors implicitly trust this module to stay complete.

## Test/build signals
- Build-time coverage is strong because any AST constructor mismatch fails compilation here or in its many consumers.
- The wide reuse of this module means regressions will surface across many semantic and normalization passes even without dedicated visitor tests.
