# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/cst.mli

## Purpose
Publishes the concrete syntax tree representation and the two supported printing functions.

## Important APIs/Data Structures
- `type cst` with terminal, nonterminal, and error constructors.
- `print : out_channel -> cst -> unit`.
- `show : out_channel -> cst -> unit`.

## Control Flow
The interface has no runtime behavior, but it codifies that CST consumers can choose either a compact or pretty-printed rendering without knowing implementation details.

## Dependencies
Exposes `Grammar.Terminal.t` and `Grammar.Production.index` through the type, so callers depend on the grammar IR.

## Integration Points
Used by interpreter/debugging code that wants a stable CST carrier type and renderer API.

## Risks
Any future change to the CST shape would ripple into all parser interpretation tooling because the type is public.

## Test/Build Signals
Implementation/signature consistency is compile-checked. Consumers exercise it indirectly by invoking CST display paths.
