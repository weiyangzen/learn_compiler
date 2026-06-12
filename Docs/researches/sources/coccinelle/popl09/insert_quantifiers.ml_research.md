# Research: sources/coccinelle/popl09/insert_quantifiers.ml

## Purpose
Adds explicit existential quantifiers to the richer `popl09` intermediate AST using free-variable analysis.

## Important APIs/Data Structures
Exports `insert_quantifiers`. Internal functions analyze free variables for `sequence`, `term`, `element`, and `dots`, then insert `SExists`, `TExists`, and quantified subterms while preserving `dots_bef_aft`.

## Control Flow
The pass recursively computes free variables with `Ast.get_fvs`, plus end-info free variables from `IfThen`. `quant_sequence` binds variables shared across adjacent sequence fragments, `quant_term` binds variables shared across test/body pairs, and helper `dots_bef_aft` rewrites stored brace terms under the current bound set.

## Dependencies
Depends on `Ast_cocci` and `Ast_popl`. Unlike the older POPL version, it defines local `inter_set` and `minus_set` helpers instead of using `Common`.

## Integration Points
Called by `popl09/popl.ml` before CTL generation. Its output is consumed by `popl09/popltoctl.ml`.

## Risks
As with the older pass, it assumes quantifiers are inserted once and treats existing existential nodes as impossible. Incorrect handling of `IfThen` or `dots_bef_aft` would change scoping semantics.

## Test/Build Signals
Compilation is the baseline signal. Semantic tests should cover `if` patterns and dots-adjacent brace cases to validate quantifier placement.
