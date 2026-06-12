# Research: sources/coccinelle/parsing_cocci/visitor_ast0.ml

## Purpose
Implements the main generic visitor over `Ast0_cocci`, supporting three traversal styles: pure combination, pure rebuilding, and combined accumulate-and-rebuild. It is the central adapter that turns user-supplied hooks into a full recursive walk over the parsed SmPL AST.

## Important APIs/Data Structures
`type mode = COMBINER | REBUILDER | BOTH` selects traversal semantics. The internal `visitor` function builds mutually recursive walkers for identifiers, expressions, types, statements, dots nodes, and top-level forms. Public constructors at the bottom expose `combiner`, `combiner_default`, `rebuilder`, `rebuilder_default`, `combiner_rebuilder`, and `combiner_rebuilder_default`.

## Control Flow
Traversal starts from the builder chosen by the caller, then recursively descends through every wrapped AST form using `Ast0.unwrap` and `Ast0.rewrap`. Helper logic such as `multibind`, `map_split_bind`, `get_option`, and `do_disj` controls aggregation order, option handling, and disjunction/conjunction traversal. The bottom section specializes the generic `visitor` core into the three exported visitor families.

## Dependencies
Depends directly on `Ast_cocci`, `Ast0_cocci`, and `Visitor_ast0_types`. It also relies on constructors and wrapper helpers provided by the AST modules.

## Integration Points
Other parsing and transformation code can instantiate custom visitors by supplying mcode handlers and node-specific callbacks. The module is designed to be reused anywhere the project needs AST0 inspection, analysis, normalization, or rewriting without re-implementing recursion.

## Risks
This file hard-codes a very large structural match over AST variants, so AST evolution is a maintenance hazard: new constructors can silently miss traversal support until explicitly added. The callback surface is also broad, which makes type errors and subtle aggregation-order mistakes easy for downstream users.

## Test/Build Signals
No local tests are embedded. Build signal is successful OCaml compilation against current `Ast0_cocci` and `Visitor_ast0_types` definitions; breakage will usually show up as exhaustiveness or type errors when the AST changes.
