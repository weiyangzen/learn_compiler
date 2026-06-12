# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/gSet.ml

## Purpose
Defines the stripped-down set signature used by Menhir for multiple interchangeable set implementations.

## Important APIs/Data Structures
- `module type S` with abstract `element` and `t`.
- Standard set operations: `empty`, `singleton`, `mem`, `add`, `remove`, `union`, `inter`, `disjoint`.
- Traversal/query operations: `iter`, `fold`, `elements`, `compare`, `equal`, `subset`, and singleton/cardinality helpers.

## Control Flow
No runtime implementation exists here; the comments define ordering and fold semantics expected from implementing modules.

## Dependencies
None beyond the OCaml module system.

## Integration Points
Used as the set-side abstraction for map domains and grammar-analysis data structures.

## Risks
Behavioral expectations such as increasing-order iteration are conventional, not statically enforced.

## Test/Build Signals
Concrete set implementations must compile against this signature; semantic correctness depends on those implementations’ own tests.
