# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/item.ml

## Purpose
`item.ml` is the core representation layer for Menhir LR items. It packs a production index and dot position into a single integer, exposes classification helpers, and implements the closure precomputation used by both LR(0) and LR(1) construction.

## Important APIs/data structures
`type t = int` is a packed `(production, position)` pair. `import`, `export`, `marshal`, `def`, `startnt`, `print`, and `classify` are the main accessors. `kind = Shift of Symbol.t * t | Reduce of Production.index` is the key control discriminator. `Map` and `Set` use Patricia maps, which makes hashed set/map use acceptable. `Closure(L)` builds a graph of item nodes with epsilon-transition metadata, mutable traversal marks, predecessor lists, and accumulated lookahead.

## Control flow
Initialization allocates one graph node per possible item, precomputes FIRST/nullability behavior for epsilon transitions, then links transitions from items whose dot is before a nonterminal. `closure` seeds node-local lookahead from the input state, traverses reachable epsilon edges, computes strongly connected components, and propagates lookahead until a fixpoint, then rebuilds an item map.

## Dependencies
Strong dependencies include `Grammar`, `Production`, `Symbol`, `Analysis.nullable_first_prod`, `Mark`, `Patricia.Big`, and the abstract `Lookahead.S`.

## Integration points
`lr0.ml` uses `Item.classify`, sets/maps, and `Closure` to build symbolic closures. `lr1.ml` and conflict explanation logic depend on the item encoding remaining stable. The comment explicitly says decoding is duplicated in `TableInterpreter`, so the packed layout is a cross-module ABI.

## Risks
The 7-bit dot-position packing assumes right-hand sides stay below 128 symbols. Several paths use `assert false`, so malformed grammar invariants fail hard. The closure implementation relies on careful mutation of marks, predecessors, and lookahead fields; subtle regressions here would corrupt all downstream automata.

## Test/build signals
There are many embedded invariants: dot bounds, start-item shape, and item/production consistency. This module has no standalone tests, so confidence comes from successful LR automaton construction, conflict explanation, and any backend consuming marshaled items.
