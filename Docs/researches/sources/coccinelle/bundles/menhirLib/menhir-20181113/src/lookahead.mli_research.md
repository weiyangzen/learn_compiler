# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/lookahead.mli

## Purpose
`lookahead.mli` defines the minimal algebra required to carry lookahead information through item-closure computation.

## Important APIs/data structures
The central artifact is `module type S` with abstract `type t` and operations `empty`, `constant`, and `union`. The comments clarify that `constant` injects a concrete `Grammar.TerminalSet.t`, while `union` is the merge operator used during closure propagation.

## Control flow
This is a declarative contract rather than executable flow. The expected lifecycle is: closure code initializes lookahead with `empty` or `constant`, then repeatedly combines propagated information with `union`.

## Dependencies
The signature mentions `Grammar.TerminalSet.t`, so it is coupled to grammar token sets even though concrete implementations can add symbolic structure.

## Integration points
`Item.Closure` is the direct consumer. `lr0.ml` provides a symbolic implementation to precompute transitions cheaply, and concrete lookahead closure is derived from the same interface.

## Risks
The interface is intentionally minimal, so semantic requirements are implicit. Implementations must make `union` associative and compatible with closure propagation; otherwise LR state construction will become unsound without the type system noticing.

## Test/build signals
Compatibility is mostly tested indirectly through successful closure computation in LR construction. Any new `Lookahead.S` implementation should be checked against canonical and symbolic closure behavior.
