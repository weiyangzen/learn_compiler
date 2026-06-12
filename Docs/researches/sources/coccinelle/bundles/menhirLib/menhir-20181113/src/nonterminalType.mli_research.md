# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/nonterminalType.mli

## Purpose
`nonterminalType.mli` defines the public API for generating the inspection-mode GADT that describes nonterminal symbols.

## Important APIs/data structures
It exposes naming helpers for the GADT type and constructors plus `nonterminalgadtdef : UnparameterizedSyntax.grammar -> IL.interface`. The commentary explains the purpose of the GADT, its inspection-only nature, and the mock-interface behavior needed in dependency modes.

## Control flow
The interface implies a one-shot generation step that requires full type knowledge except in dependency-oriented fallback modes.

## Dependencies
It depends on `IL` and `UnparameterizedSyntax`.

## Integration points
Backends that emit inspection APIs and build modes that need mock `.mli` generation rely on this contract.

## Risks
The signature looks simple, but the comments show it participates in tricky build-order and dependency-tracking scenarios. Consumers need to respect those mode assumptions.

## Test/build signals
The interface documentation itself identifies the main signals: inspection builds, inference-enabled builds, and depend-mode mock interfaces.
