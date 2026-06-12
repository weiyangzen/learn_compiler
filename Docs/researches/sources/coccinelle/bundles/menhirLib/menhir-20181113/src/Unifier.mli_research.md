# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Unifier.mli

## Purpose
This interface defines a reusable first-order unification functor over a client-defined signature.

## Important APIs/Data Structures
- `module type STRUCTURE` describes shallow terms and pairwise traversal.
- `Make` exposes abstract `type variable`, `fresh`, `structure`, `unify`, and `decode`.
- Deep decoded `term` values are `TVar` or `TNode`.
- `exception Unify` and `exception Occurs` expose the two failure modes.

## Control Flow
Clients instantiate `Make`, create variables optionally carrying shallow structure, repeatedly call `unify`, and decode afterward if they need a tree view.

## Dependencies
The signature is generic except for its reliance on the client-supplied `STRUCTURE`.

## Integration Points
This is Menhir’s general unification substrate; `SortUnification` specializes it to sort arrows.

## Risks
The interface warns that `decode` loses sharing and can therefore be expensive. Callers also need to understand that `structure` observes the current representative state, not an immutable original payload.

## Test/Build Signals
Contract tests should confirm exception behavior, visibility of merged structure through `structure`, and the shape of decoded terms after nested unifications.
