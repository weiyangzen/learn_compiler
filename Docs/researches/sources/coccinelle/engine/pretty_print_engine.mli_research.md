# Research: sources/coccinelle/engine/pretty_print_engine.mli

## Purpose
This interface exposes the engine-specific pretty-printers that other modules use for debugging bindings and CTL formulas.

## Important APIs/Data Structures
- Binding printers for both `Ast_c.metavar_binding_kind` and `Lib_engine.metavar_binding_kind2`.
- `pp_binding2_ctlsubst` for `Ast_ctl.generic_substitution` values.
- `pp_predicate` and `pp_ctlcocci` as the main high-level printers.

## Control Flow
The interface is purely printer-oriented. Functions print to the shared formatting backend and return `unit`.

## Dependencies
It exposes types from `Ast_c`, `Lib_engine`, and `Ast_ctl`, confirming that it is meant to bridge engine data with the formatting subsystem.

## Integration Points
Any diagnostic path that wants readable predicate or environment dumps should import this signature instead of re-encoding variants locally.

## Risks
Because the API is printer-only and stateful via global formatting backends, callers need to understand that these functions perform output side effects rather than pure string conversion, except for the internal helper not exported here.

## Test/Build Signals
Compilation checks cover variant exhaustiveness through the implementation. Runtime use is mostly in debugging and tracing paths.
