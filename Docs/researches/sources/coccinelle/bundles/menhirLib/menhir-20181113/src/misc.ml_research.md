# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/misc.ml

## Purpose
`misc.ml` is a grab bag of shared utilities for options, singleton extraction, memoizing integer-indexed functions, string formatting, queue folds, stable list mapping, name normalization, encoding tables, and small combinators used throughout Menhir.

## Important APIs/data structures
High-value helpers include `unSome`, `single`, `tabulate`/`tabulateb`/`tabulateo`, `separated_*_to_string`, `inverse`, `index`, `materialize`, `qfold`/`qiter`, `smap`/`smapa`, `normalize`, `postincrement`, `map_opt`, `new_encode_decode`, `new_claim`, `best`, `levels`, `dup`, `once`, `ListExtras.equal/hash`, `count`, `nth`, and `array_for_all`.

## Control flow
Most functions are pure helpers, but a few maintain internal mutable tables or counters. `tabulate*` functions build memo arrays eagerly. `materialize` reconstructs explicit lists from parent-pointer hash tables. `qfold` and `qiter` repeatedly drain queues while allowing the callback to enqueue more work. `new_encode_decode` and `new_claim` return stateful closures over mutable hash tables.

## Dependencies
The module relies on standard OCaml collections plus project types like `StringMap`.

## Integration points
This module is referenced almost everywhere: LR graph traversals use queue helpers, naming logic uses `normalize` and `postincrement`, grammar validation uses `dup`, and code generators/diagnostics use the English formatting helpers.

## Risks
Several functions assume strong invariants and fail abruptly (`unSome`, `single`). Because this module centralizes many low-level helpers, subtle behavior changes can have wide blast radius. Some helpers optimize for physical equality preservation (`smap`, `tabulate*`-style reuse), so refactors that ignore allocation behavior may affect performance.

## Test/build signals
This file has many implicit contracts but no local tests. Stability is observed through broad build/test coverage of grammar normalization, automaton construction, formatting, and name generation across the project.
