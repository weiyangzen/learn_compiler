# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/default.mli

## Purpose
Declares the default-reduction query API that other Menhir phases use after LR(1) construction.

## Important APIs/Data Structures
- `has_default_reduction`.
- `has_reduction`.
- `causes_an_error`.

## Control Flow
No executable logic is present, but the types show that callers query state/token behavior after a one-time global computation performed by the implementation.

## Dependencies
The signature exposes `Grammar.Lr1.node`, `Grammar.Production.index`, and `Grammar.Terminal.t`, tying clients to the grammar automaton abstraction.

## Integration Points
Back-ends and diagnostic modules use these queries instead of reading raw reduction maps directly.

## Risks
The interface does not expose how defaults are chosen, so behavioral changes behind the same API can alter parser semantics without caller changes.

## Test/Build Signals
Compile-time conformance is straightforward; runtime confidence comes from parser generation and automaton diagnostics.
