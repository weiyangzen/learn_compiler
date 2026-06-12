# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Engine.mli

## Purpose
Declares the public entry point for the runtime parser engine functor.

## Important APIs/data structures
The file exposes `module Make (T : TABLE)` and states that the resulting module satisfies `ENGINE` while pinning `token`, `semantic_value`, `production`, and `'a env` to the table implementation. The `'a env` type is concretely tied to `EngineTypes.env`.

## Control flow
There is no executable logic here. Control flow is deferred to `Engine.ml`; this file exists to expose only the supported surface while keeping the implementation swappable.

## Dependencies
Depends on `EngineTypes` for `TABLE` and `ENGINE` signatures and for the concrete environment type alias.

## Integration points
Generated parsers and library clients instantiate this functor instead of depending on `Engine.ml` internals directly. The signature keeps the runtime aligned with the incremental interfaces described in `IncrementalEngine.ml`.

## Risks
The interface is intentionally thin, so most risk is contract drift: if `Engine.ml` changes checkpoint behavior or environment representation without preserving this signature, downstream generated parsers break.

## Test/build signals
Compilation against the `ENGINE` signature is the main signal. Menhir bootstrap targets and any generated parser built in `--table` mode exercise this contract indirectly.
