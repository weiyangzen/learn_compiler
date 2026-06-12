# Research: sources/coccinelle/parsing_cocci/context_neg.ml

## Purpose
`context_neg.ml` identifies which minus and plus subtrees are structurally identical enough to be reclassified as context, and which remaining pieces stay as true deletions or additions. It is the bridge between raw minus/plus AST0 trees and the context-sensitive replacement model used by later transformation passes.

## Important APIs/Data Structures
- `context_neg : Ast0_cocci.rule -> Ast0_cocci.rule -> (Ast0_cocci.top_level * Ast0_cocci.top_level) list` aligns minus and plus top-level fragments and annotates shared structure.
- Public hash tables `minus_table` and `plus_table` map index paths to `(Ast0.anything * int Common.set list)` style payloads that capture candidate context nodes and their child-context signatures.
- Internal `kind = Neutral | AllMarked of Ast.count | NotAllMarked` classifies whether a subtree is entirely marked.
- Internal `node = Token | Recursor | Bind` records the token indices, token kinds, and nested context signatures produced by the classifier.

## Control Flow
- `collect_plus_lines` first records physical line numbers of plus tokens to support disjunction-specific heuristics.
- `classify` runs a large visitor over a minus or plus tree, building `node` summaries, recording candidate context nodes into the appropriate hash table, and rewriting `mcodekind` when an entire subtree is all plus or all minus.
- `traverse` walks the minus table, looks up matching plus entries by index path, checks root structural equality and child-context equality, then assigns fresh shared indices and `CONTEXT` mcode kinds to both sides.
- `realign` and `collect_up_to` reshape top-level plus fragments so they correspond to minus fragments by logical-line ranges before classification.
- `context_neg` orchestrates whencode contextification, realignment, compatibility checks, minus-only completeness checks, plus-line collection, classification, and table traversal.

## Dependencies
- Uses `Ast_cocci`, `Ast0_cocci`, `Visitor_ast0`, `Visitor_ast0_types`, and `Unparse_ast0`.
- Relies heavily on `Index.*` accessors for stable index-path extraction.
- Calls into `Compute_lines.compute_statement_dots_lines` when concatenating plus fragments during top-level realignment.
- Reads global parser flags such as `Flag.make_hrule`.

## Integration Points
- `function_prototypes.ml` uses `Context_neg.context_neg` to merge synthetic minus and plus prototype trees before insertion.
- Downstream insertion/rewrite logic expects this pass to have converted reusable shared structure to `CONTEXT` and preserved only true replacements as `MINUS`/`PLUS`.
- External callers may inspect `minus_table` and `plus_table` for debugging or later pipeline stages.

## Risks
- The module is highly coupled to exact `Ast0` node shapes and indexing behavior; AST changes can silently alter context detection quality.
- It uses mutable global tables and refs, so the implementation is not thread-safe or reentrant.
- Compatibility checking is policy-heavy and contains special top-level restrictions; subtle rule-shape changes may trigger hard `failwith` paths.
- Equality and classification logic intentionally strips or ignores some `whencode` structure, which is correct only if surrounding phases preserve those assumptions.

## Test/Build Signals
- No dedicated tests are defined in the module.
- Compile-time coverage is good because most AST constructors are pattern matched explicitly.
- High-value regression scenarios are mixed minus/plus rules with disjunctions, nests, top-level declarations, function prototypes, and `whencode`, because those drive the custom alignment and equality logic.
