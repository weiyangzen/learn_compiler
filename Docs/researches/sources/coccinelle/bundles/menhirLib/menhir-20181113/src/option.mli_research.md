# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/option.mli

## Purpose
`option.mli` publishes a tiny option utility API with one intentionally dangerous projection helper.

## Important APIs/data structures
The interface exports `map`, `iter`, `fold`, `project`, `equal`, and `hash`. The inline warning on `project` explicitly says it calls `exit 1` on failure.

## Control flow
The signature models standard option combinators plus a fatal projection step for already-reported error states.

## Dependencies
It is self-contained.

## Integration points
This interface helps keep older codebases uniform without depending on newer standard-library `Option` modules, while still supporting Menhir’s fatal-after-diagnostic flow.

## Risks
The main risk is semantic surprise: `project` is not a normal safe accessor. Any caller using it in library-like code rather than top-level tool code can terminate the process unexpectedly.

## Test/build signals
Callers should exercise failure paths that intentionally end the process after printing diagnostics. The signature comment is the key warning signal.
