# Research: sources/gcc/gcc/m2/gm2-libs-iso/TERMINATION.def

## Purpose
`TERMINATION` exists to provides facilities for enquiries concerning the occurrence of termination events.

## Important APIs/data structures
- Procedure/API entry points: `IsTerminating`, `HasHalted`.
- Source comments highlight: `IsTerminating` Returns true if any coroutine has started program termination and false otherwise.; `HasHalted` Returns true if a call to HALT has been made and false otherwise..

## Control flow
- The interface is organized in source order around `IsTerminating, HasHalted`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `IsTerminating, HasHalted` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `TERMINATION` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- External code binds to the interface through `IsTerminating, HasHalted` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- A basic regression harness would at minimum compile a client that imports `TERMINATION` and touches representative entry points such as `IsTerminating, HasHalted`.
