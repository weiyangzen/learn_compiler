# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/parserAux.mli

## Purpose
`parserAux.mli` exposes parser-shared early AST types and helper routines used while Menhir parses its own grammar language.

## Important APIs/data structures
It declares the `early_*` producer/production types plus helpers for precedence-level creation, shared-action validation, producer normalization, `%prec` override selection, producer-name extraction, and OCaml identifier validation.

## Control flow
The signature defines an early normalization workflow: build `early_productions`, validate them, normalize missing producer identifiers, then carry forward precedence and naming metadata into later AST phases.

## Dependencies
It depends on `Stretch`, `Syntax`, and parser-facing source-position and precedence-level types.

## Integration points
The two parser implementations use this interface as a common semantic helper layer, which reduces divergence between parser frontends.

## Risks
Because these helpers influence early AST shape, interface changes here would ripple into both parser variants and any downstream code that expects normalized producer naming.

## Test/build signals
Parser bootstrap and self-hosting grammar parsing are the main validation signals for this interface.
