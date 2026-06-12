# Research: sources/coccinelle/coccinelle.mli

## Purpose
This interface exposes the minimal OCaml embedding surface for Coccinelle: one function that accepts a command-line-like string and runs the tool.

## Important APIs/Data Structures
- `val coccinelle : string -> unit`
  - Input is a whitespace-delimited argument string.
  - Output is `unit`; success and failure are communicated through side effects or exceptions.

## Control Flow
1. External OCaml code calls `coccinelle` with a command-line argument string.
2. The implementation resets global engine state and delegates to the standard entrypoint.

## Dependencies
- The interface itself is tiny, but it stands on top of the full Coccinelle module graph implemented in `coccinelle.ml`.

## Integration Points
- This is the official contract for in-process OCaml callers.
- Its minimalism intentionally hides the large amount of state-reset machinery behind a simple entrypoint.

## Risks
- The interface encourages string-based invocation rather than a typed argument structure, which preserves CLI familiarity but loses type safety and quoting fidelity.
- Because only one function is exposed, callers needing structured results must rely on side effects, files, or deeper internal modules.

## Test/Build Signals
- The interface implies that embedding support is intentionally narrow and CLI-shaped.
- Compile-time signal is straightforward: the implementation must continue to provide exactly this one entrypoint.
