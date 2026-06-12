# Research: sources/coccinelle/enter.mli

## Purpose
This interface publishes the minimal embedding surface for the main `spatch` driver.

## Important APIs/Data Structures
- `main_with_better_error_report : string list -> unit`
- `reinitialize : unit -> unit`

## Control Flow
The interface separates one-shot execution from state reset. This is enough for OCaml callers to invoke the CLI logic programmatically and then restore baseline global state before another run.

## Dependencies
The signature is intentionally small and avoids exposing the large internal option state declared in the implementation.

## Integration Points
`sources/coccinelle/main.ml` uses `main_with_better_error_report` as its only direct dependency on the CLI driver. Embedding or scripting code can use `reinitialize` to avoid flag leakage across invocations.

## Risks
The tiny surface hides the fact that execution depends on extensive global mutable state across many modules. Callers need to know to invoke `reinitialize` when making repeated programmatic calls.

## Test/Build Signals
Build coverage is straightforward because the interface is small. Runtime confidence comes from repeated-invocation scenarios and the top-level executable path.
