# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/item.mli

## Purpose
`item.mli` defines the public contract for LR(0) items and for closure precomputation over item sets. It is the abstraction boundary that allows later automaton stages to treat items as opaque values instead of depending on their packed integer layout.

## Important APIs/data structures
The signature exposes abstract `type t`, conversion helpers `import`, `export`, and `marshal`, structural helpers `equal`, `def`, `startnt`, `print`, and `classify`, plus `kind = Shift ... | Reduce ...`. It also publishes `Set` and `Map` implementations and the `Closure(Lookahead.S)` functor with `type state = L.t Map.t` and `closure`.

## Control flow
The file itself is declarative, but it defines the expected call sequence: clients construct/import items, inspect them via `def` or `classify`, and pass item-to-lookahead maps into `Closure.closure` to compute epsilon closure. The interface makes the closure phase parametric over the lookahead representation.

## Dependencies
It depends on `Grammar` names such as `Production.index`, `Nonterminal.t`, `Symbol.t`, `GSet.S`, `GMap.S`, and `Lookahead.S`.

## Integration points
This signature is consumed by LR construction modules, table backends, and any code that needs stable item ordering or lookup. The `marshal` comment explicitly ties the interface to the table backend and `TableInterpreter`.

## Risks
The interface hides representation but not semantic assumptions. Consumers can still rely on ordering, set/map behavior, and the stability of `marshal`; changing those contracts would ripple into parser generation and table interpretation.

## Test/build signals
Build success requires `.ml` and `.mli` agreement on the packed-item ABI and closure signature. The comments around table decoding and closure precomputation are strong compatibility signals for regression testing.
