# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/EngineTypes.ml

## Purpose
Defines the shared runtime data structures and signatures that parameterize Menhir's engine implementations.

## Important APIs/data structures
Public record types `('state, 'semantic_value) stack` and `('state, 'semantic_value, 'token) env` expose parser stack cells and execution state to semantic actions. `TABLE` is the key contract: it supplies token decoding, productions, action/goto tables, default reduction logic, semantic actions, logging hooks, and reduction capability tests. The file also defines `MONOLITHIC_ENGINE`, `INCREMENTAL_ENGINE_START`, and `ENGINE` module types.

## Control flow
This file contains no runtime algorithm, but it shapes all runtime control flow by describing continuation-based table queries such as `default_reduction` and `action`. Those continuation signatures explain why `Engine.ml` can avoid allocating intermediate action values.

## Dependencies
Depends on `IncrementalEngine.INCREMENTAL_ENGINE` for the composed `ENGINE` signature and on `Lexing.position` for stack and environment locations.

## Integration points
`Engine.ml`, generated table interpreters, and inspection helpers all depend on these public types. The explicit stack and env visibility is what allows user semantic actions and advanced recovery code to inspect parser state.

## Risks
This file deliberately exposes low-level runtime representation, so invariants are partly social: semantic actions must pop/push correctly, `goto_prod` and `semantic_action` must agree on stack shape, and logging hooks must not perturb execution. Mis-specified table implementations can corrupt the engine.

## Test/build signals
The bootstrap build compiles every engine consumer against these signatures. Parser generation or runtime failures after table changes are strong indicators that `TABLE` invariants were violated.
