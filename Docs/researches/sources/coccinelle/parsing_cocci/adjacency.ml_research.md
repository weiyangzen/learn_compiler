# Research: sources/coccinelle/parsing_cocci/adjacency.ml

## Purpose
This module computes adjacency metadata for `Ast0_cocci` rules. The metadata tracks relative token proximity and whether ellipsis-like constructs end a removable region, which later phases use when deciding how modified code should be removed or matched.

## Important APIs/Data Structures
- `compute_adjacency : Ast0_cocci.rule -> Ast0_cocci.rule`: the only exported entry point.
- `Ast.adj` fields used here: `counter` and mutable `ender`.
- `redo`: special-case fixer for minus-braced statement bodies that follow context `)` tokens.
- Local `mcode` and `string_mcode` rebuild callbacks: attach fresh adjacency values to tokens and string fragments.
- `Visitor_ast0.rebuilder` and `Visitor_ast0_types.rebuilder_rec_top_level`: generic AST0 rebuilding infrastructure used to traverse the rule.

## Control Flow
- `compute_adjacency` initializes mutable `prev` and `counter` state.
- `get_adj` creates a fresh adjacency record from the current counter and saves it as `prev`.
- `string_mcode` treats ellipsis spellings (`...`, `<...`, `...>`, `<+...`, `...+>`) specially: it marks the previous adjacency as an ender, increments the counter for context ellipses, and refuses unexpected mcode kinds.
- The custom `statement` rebuilder post-processes control-structure nodes (`IfThen`, `IfThenElse`, `While`, `For`, `ScopedGuard`, `Iterator`) to assign fresh fake-node adjacency and optionally adjust child blocks via `redo`.
- The final result is a rebuilt rule produced by mapping the rebuilder over each top-level node.

## Dependencies
- `Ast0_cocci`: source rule representation and wrapping helpers.
- `Ast_cocci`: target adjacency record type.
- `Visitor_ast0` and `Visitor_ast0_types`: reusable rebuild traversal.

## Integration Points
- This pass is an AST0 normalization/enrichment step that should run before phases relying on adjacency-aware removal semantics.
- It mutates adjacency records attached to tokens and synthetic statement markers, so downstream passes can interpret neighboring minus/context code more accurately.
- The `.mli` keeps the external surface intentionally narrow, signaling that callers should use only `compute_adjacency`.

## Risks
- The algorithm relies on mutable shared state (`prev`, `counter`, and `ender`), so its correctness depends on the exact traversal order supplied by the rebuilder.
- Unexpected mcode kinds on ellipsis tokens raise `failwith`, making malformed or newly introduced token categories a hard failure.
- `redo` encodes a very specific heuristic for braces after context `)`; if AST shapes change, this fix-up can become stale.

## Test/Build Signals
- Compile-time signal: `adjacency.ml` must satisfy the one-function interface in `adjacency.mli`.
- Functional confidence comes from later phases that consume `Ast.adj` not miscomputing removals; there are no local tests here.
- Pattern-match coverage over key statement forms is a maintenance signal: new statement variants may need explicit adjacency handling.

