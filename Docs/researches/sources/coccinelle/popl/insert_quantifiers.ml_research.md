# Research: sources/coccinelle/popl/insert_quantifiers.ml

## Purpose
Introduces existential quantifiers into the POPL intermediate AST based on shared free variables. The pass makes variable dependencies explicit before CTL generation.

## Important APIs/Data Structures
The key exported function is `insert_quantifiers`. Internal analysis functions are `fvs_sequence`, `fvs_element`, `fvs_dots`, `quant_sequence`, `quant_element`, and `quant_dots`.

## Control Flow
The pass first computes free variables using `Ast.get_fvs` and `Common` set operations. It then walks sequences and dots, introducing `SExists`, `EExists`, and `DExists` nodes when free variables are shared across adjacent or nested substructures and not already bound.

## Dependencies
Uses `Ast_cocci` for free-variable extraction, `Ast_popl` for the output structure, and `Common.union_set`, `Common.inter_set`, and `Common.minus_set` for set calculations.

## Integration Points
Called from `popl.ml` after `insert_befaft`. The resulting quantified AST is consumed directly by `popltoctl`.

## Risks
The implementation assumes quantifiers are inserted in a single disciplined phase and treats preexisting existential nodes as impossible. Any bug in free-variable computation or binding order would produce incorrect scoping in the generated CTL.

## Test/Build Signals
Compilation validates AST compatibility. Runtime confidence depends on tests comparing generated CTL or match behavior for patterns with shared metavariables across sequence and dots boundaries.
