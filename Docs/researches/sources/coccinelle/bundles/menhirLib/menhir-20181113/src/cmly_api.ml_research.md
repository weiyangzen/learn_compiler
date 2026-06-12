# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/cmly_api.ml

## Purpose
This file defines the public SDK-facing API for reading and inspecting `.cmly` grammar snapshots.

## Important APIs/Data Structures
- `module type INDEXED` abstracts finite integer-backed domains with iteration/tabulation helpers.
- `module type GRAMMAR` exposes indexed views of terminals, nonterminals, productions, LR states, attributes, and printable renderings.
- Nested modules `Range`, `Attribute`, `Grammar`, `Terminal`, `Nonterminal`, `Action`, `Production`, `Lr0`, `Lr1`, and `Print` define the inspection surface.

## Control Flow
There is no executable logic; the file is a type-level contract. The API is organized so a `.cmly` reader can present all entities as abstract integer-backed indexes plus accessor functions and pretty-printers.

## Dependencies
The API is mostly self-contained, with a deliberate dependency on `Keyword.keyword` in `Action.keywords`.

## Integration Points
`cmly_read` implements this `GRAMMAR` signature from a serialized file, and external tools built on MenhirSdk consume it to inspect grammars and automata without linking against Menhir’s internal compiler modules.

## Risks
As a public SDK boundary, changes here would ripple into tooling. The choice to expose private-int aliases means stability depends on preserving index semantics even if internal storage changes.

## Test/Build Signals
Compatibility tests should cover each accessor family, index bounds, and pretty-printer output over representative grammars loaded from `.cmly` files.
