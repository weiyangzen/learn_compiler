# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/tableBackend.mli

## Purpose
This interface exposes the table-based parser backend as a functor that produces an `IL.program`.

## Important APIs/Data Structures
- `module Run (T : sig end) : sig val program : IL.program end` is the complete public surface.
- The functor shape matches Menhir's convention of using a dummy parameter to control initialization timing and side effects.

## Control Flow
- Interface-only file. The meaningful control flow is that applying the functor materializes a code-generation result, rather than exposing incremental builder functions.

## Dependencies
- Depends on the `IL.program` type from the intermediate language layer.

## Integration Points
- Higher-level build orchestration can select this backend, instantiate `Run`, and hand `program` to a printer or emitter.
- The small signature hides extensive internal coupling to grammar and automaton modules.

## Risks
- Because only the final `program` is exposed, any caller wanting intermediate table data must either rederive it elsewhere or change the implementation.

## Test/Build Signals
- The intentionally tiny signature signals a backend boundary: correctness is judged almost entirely by the generated `IL.program`.
