# Research: sources/coccinelle/python/yes_pycocci.mli

## Purpose
Publishes the full Python bridge interface and several implementation details used by the enabled Python backend.

## Important APIs/Data Structures
Exports `StringMap`, `Pycocciexception`, interpreter state refs, module lookup helpers, wrapper functions for constructing Python objects, environment tracking, initialization helpers, variable marshaling functions, script execution entry points, query helpers, and flush/finalization functions.

## Control Flow
The interface partitions the backend into module management, initialization, OCaml-to-Python wrapping, per-run state reset, variable access, and query execution.

## Dependencies
Its types depend on `Py.Object.t`, `Coccilib.Ast_c.metavar_binding_kind`, `Ast_c`, and `Ast_cocci`.

## Integration Points
It is the typed contract satisfied by `yes_pycocci.ml` and may be used by internal callers that need more than the abstract `pycocci.mli` surface.

## Risks
Exposing many internals such as mutable refs and helper wrappers increases coupling to this specific implementation.

## Test/Build Signals
Compilation against the implementation and against internal consumers is the primary build signal.
