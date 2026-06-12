# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/MySet.ml

## Purpose
Implements a compact balanced binary-tree set with one nonstandard property: `add` preserves physical identity when inserting an existing element.

## Important APIs/data structures
`Make(Ord)` defines `type t = Empty | Node of t * elt * t * int` and exports `empty`, `add`, `find`, and `iter`. Internal helpers `height`, `create`, and `bal` maintain AVL-like balance with height difference at most two.

## Control flow
Insertion descends by `Ord.compare`, rebuilds only the changed path, and uses physical equality to return the original tree when the element is already present. `find` is a standard BST lookup. `iter` is in-order traversal.

## Dependencies
Requires only `Map.OrderedType`.

## Integration points
`LRijkstraCore.ml` relies on the physical-identity guarantee of `M.add` in its fact set deduplication: if `add` returns the same set object, the fact was already known.

## Risks
This is deliberately narrower than OCaml's standard `Set`. There is no remove, union, or cardinality. Clients that depend on physical sharing semantics must not swap in an arbitrary set implementation.

## Test/build signals
Indirect validation comes from `LRijkstraCore` deduplication behavior. Any regression in `add` identity semantics would distort fact counts and search performance.
