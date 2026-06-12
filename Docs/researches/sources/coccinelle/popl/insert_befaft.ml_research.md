# Research: sources/coccinelle/popl/insert_befaft.ml

## Purpose
Populates `DInfo` nodes with the statement elements that may occur immediately before or after dots regions. This enriches the intermediate AST so later CTL generation can reason about boundaries around `...`.

## Important APIs/Data Structures
Main entry point is `insert_befaft : Ast_popl.sequence -> Ast_popl.sequence`. Internal helpers include `get_before`, `get_after`, `get_first`, and their element/dots variants.

## Control Flow
The pass performs two recursive sweeps. `get_before` propagates accumulated predecessor elements into each `DInfo`, and `get_after` propagates successor elements, using `get_first` to compute possible first elements of nested sequences and `Common.union_set` to merge alternatives.

## Dependencies
Depends on `Ast_popl` and `Common.union_set`.

## Integration Points
Used by `popl.ml` between translation and quantifier insertion. The populated before/after lists are then consumed by `popltoctl` when building temporal constraints around dots.

## Risks
The pass assumes quantifier constructors like `SExists`, `EExists`, and `DExists` are absent and treats their presence as impossible. Incorrect set-union semantics or missed nested cases would directly weaken the precision of generated CTL formulas.

## Test/Build Signals
There are no direct tests here; correctness is reflected indirectly in POPL-to-CTL behavior on patterns containing dots. Compilation and exhaustive traversal over the current `Ast_popl` variants are the immediate build signals.
