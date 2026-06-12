# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/cmly_write.mli

## Purpose
This interface exposes `.cmly` emission from the currently loaded grammar and automaton.

## Important APIs/Data Structures
- `write : string -> unit` is the sole public API.

## Control Flow
Callers pass a filename; the implementation gathers information from compiler-global modules and writes the serialized snapshot as a side effect.

## Dependencies
The signature is intentionally small and hides its reliance on `Front`, `Grammar`, `Lr0`, and `Lr1`.

## Integration Points
This is used by the backend driver to emit MenhirSdk-consumable grammar snapshots.

## Risks
The interface offers no explicit error channel, so failures surface via exceptions from file I/O or upstream global state access.

## Test/Build Signals
Integration tests should verify that invoking `write` produces a readable `.cmly` file consistent with the current grammar.
