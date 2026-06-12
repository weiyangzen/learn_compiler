# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/derivation.ml

## Purpose
Implements linear derivation trees and contexts used to explain parser behavior along a single focused derivation path instead of a full branching parse tree.

## Important APIs/Data Structures
- Core tree types: `tree = TEmpty | TRooted of Symbol.t * forest`, `forest = tree level`.
- Context types: `ctree`, `cforest`, exported as abstract `context`.
- Constructors: `empty`, `tail`, `build`, `prepend`.
- Factorization utilities: `punch_tree`, `punch_forest`, `fill_tree`, `fill_forest`, `common_tree`, `common_forest`, `factor`.
- Printers: `print`, `printc`.

## Control Flow
Construction functions build list-like focused forests from production RHS arrays. Display functions recursively print one derivation level per line, aligning descendants using shared indentation state in a module-level `Buffer`. Factoring proceeds in two phases: `punch_*` extracts the maximal context from one derivation, then `common_*` intersects that context with others and reconstructs residuals; `factor` folds this process across a nonempty `Item.Map`.

## Dependencies
Depends on `Grammar` for `Symbol` and `Item.Map`. Internal equality checks use `Symbol.lequal`.

## Integration Points
This structure is suited to explanation tooling where multiple derivations share a long common prefix and only the differing focused suffix should remain explicit.

## Risks
The code assumes focus positions are valid and uses `assert false` when asked to build from a terminal focus or factor an empty family. The shared global buffer makes the printers non-reentrant.

## Test/Build Signals
The implementation is pure enough that compiler checks catch most issues. Meaningful validation comes from derivation-explanation consumers that exercise `factor`, `print`, and `printc`.
