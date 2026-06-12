# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/unionFind.mli

## Purpose
Defines the public contract for Menhir's union-find abstraction without exposing the mutable graph representation.

## Important APIs/Data Structures
- Abstract type `'a point`.
- Constructors/accessors: `fresh`, `get`, `set`.
- Equivalence operations: `union`, `equivalent`.

## Control Flow
The interface exposes only class-level operations, intentionally hiding path-compression and weight-balancing details. Users create singleton classes and then merge/query them through the provided functions.

## Dependencies
The comments tie the implementation to Tarjan-style union-find. Otherwise this interface has no module dependencies.

## Integration Points
Any Menhir pass that needs equivalence classes can depend only on this `.mli` and stay decoupled from implementation details. The abstract type prevents accidental mutation outside the module.

## Risks
The asymmetric `union` descriptor rule is documented here and can surprise callers expecting symmetric merge behavior. Since descriptors are mutable via `set`, external invariants must be maintained by users.

## Test/Build Signals
As an interface file, its main build signal is signature compatibility with `unionFind.ml`. Consumer code type-checking against this API is the practical regression detector.
