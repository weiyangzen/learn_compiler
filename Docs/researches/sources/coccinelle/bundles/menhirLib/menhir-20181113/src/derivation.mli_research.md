# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/derivation.mli

## Purpose
Exposes an abstract API for linear derivations and derivation contexts while hiding the internal tree/context representation.

## Important APIs/Data Structures
- Abstract types `t` and `context`.
- Construction helpers `empty`, `tail`, `build`, `prepend`.
- `factor : t Item.Map.t -> context * t Item.Map.t`.
- Printers `print` and `printc`.

## Control Flow
The signature implies a workflow of constructing derivations, factoring common context across a nonempty family, and rendering either the result or the context.

## Dependencies
Depends on `Grammar.Symbol` and `Grammar.Item.Map`.

## Integration Points
Consumers get explanation-oriented operations without depending on the exact tree encoding, which preserves implementation freedom.

## Risks
The API requires callers to respect preconditions such as valid RHS positions and nonempty maps for `factor`; these are enforced internally, not expressed in the types.

## Test/Build Signals
Signature matching is compile-checked. Higher-level explanation features provide the real behavioral signal.
