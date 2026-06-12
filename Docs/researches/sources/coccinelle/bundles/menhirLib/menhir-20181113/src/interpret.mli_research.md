# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/interpret.mli

## Purpose
Declares the public surface of Menhir’s interpretation and error-message tooling.

## Important APIs/Data Structures
- `run : unit -> unit` handles the relevant command-line modes.
- `default_message : string` is the placeholder inserted by `--list-errors`.
- `print_messages_item : Nonterminal.t * Terminal.t list * ReferenceInterpreter.target -> unit`.

## Control Flow
The interface reveals that most behavior is process-level command handling, while still allowing other modules to reuse the `.messages` item formatter.

## Dependencies
Public types depend on `Grammar` and `ReferenceInterpreter.target`.

## Integration Points
Main driver code can call `run` to let this module intercept interpretation/error modes before parser generation continues.

## Risks
The narrow signature hides a large amount of file-format and CLI behavior, so external callers must treat `run` as a terminal side-effectful entry point.

## Test/Build Signals
Compile-time conformance is simple. Runtime testing focuses on CLI modes and `.messages` formatting.
