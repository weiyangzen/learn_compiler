# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/SelectiveExpansion.ml

## Purpose
This module specializes parameterized nonterminals after sort inference. It traverses the grammar as a graph of `(nonterminal, instantiation)` labels and emits a rewritten grammar where some or all parameters have been expanded away.

## Important APIs/Data Structures
- `type mode = ExpandHigherSort | ExpandAll` selects partial or complete specialization.
- `type instantiation = parameter option list` records which formal parameters are concretized and which remain residual.
- `type label = nonterminal * instantiation` is the graph node identity used for memoization and name generation.
- `expand : mode -> sorts -> grammar -> grammar` packages the `Run` functor and returns the transformed grammar.
- Internal helpers such as `recognize`, `instantiation_env`, `visit`, and `mangle` drive specialization and rule emission.

## Control Flow
`expand` instantiates `Run`, which seeds a work queue from parameter-free rules plus `%type`, `%on_error_reduce`, and `%attribute` declarations. `recognize` rewrites source-namespace applications into target-namespace applications, deciding how much to specialize based on `mode` and sort information. Each discovered `label` is queued; `visit` checks a mark table, builds an environment from formal parameters to actuals, rewrites branches with `subst_branches`, copies relevant attributes, and emits exactly one specialized rule. After traversal, declaration lists are rewritten and higher-sort attribute entries are filtered to only keep symbols that survived the expansion.

## Dependencies
It depends on `Syntax` for grammar ASTs, `GroundSort` and `SortInference.sorts` for sort-guided decisions, `Parameters` for equality/hash/printing/app construction, `StringMap`, `Queue`, `Hashtbl`, `Memoize`, and several `Misc` helpers for claiming unique normalized names and iterating the work queue.

## Integration Points
This pass assumes anonymous rules were removed earlier and relies on sort inference having already validated the grammar. Its output feeds later Menhir stages as an ordinary rewritten grammar with new mangled nonterminal names and rewritten declaration payloads.

## Risks
`ExpandAll` can be nonterminating if the caller skipped the grammar-safety check mentioned in the interface. Name generation relies on normalized mangled names being collision-free; collisions are treated as internal errors. Several `assert false` branches document phase ordering assumptions, so reordering front-end passes would break this module quickly.

## Test/Build Signals
The file has many defensive assertions around arity, anonymous-rule elimination, and label uniqueness, which are good indicators for regression tests. Useful signals are: partial expansion keeps residual `*`-sorted parameters, complete expansion removes all parameters, `%attribute` declarations survive only for reachable specialized symbols, and mangled names remain stable enough for downstream codegen.
