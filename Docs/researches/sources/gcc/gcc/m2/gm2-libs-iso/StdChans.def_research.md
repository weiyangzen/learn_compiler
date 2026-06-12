# Research: sources/gcc/gcc/m2/gm2-libs-iso/StdChans.def

## Purpose
`StdChans` exists to access to standard and default channels.

## Important APIs/data structures
- Type layer: `ChanId`.
- Procedure/API entry points: `StdInChan`, `StdOutChan`, `StdErrChan`, `NullChan`, `InChan`, `OutChan`, `ErrChan`, `SetInChan`, ....
- Source comments highlight: `StdInChan` Returns the identity of the implementation-defined standard source for program input.; `StdOutChan` Returns the identity of the implementation-defined standard source for program output.; `StdErrChan` Returns the identity of the implementation-defined standard destination for program error messages.; `NullChan` Returns the identity of a channel open to the null device..

## Control flow
- The interface is organized in source order around `StdInChan, StdOutChan, StdErrChan, NullChan, InChan, OutChan, ErrChan, SetInChan, SetOutChan, SetErrChan`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `StdInChan, StdOutChan, StdErrChan, NullChan, InChan, OutChan, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `IOChan`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `StdChans` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- Its integration edges are visible in the imported types and modules: `IOChan`.
- External code binds to the interface through `StdInChan, StdOutChan, StdErrChan, NullChan, InChan, OutChan, ErrChan, SetInChan, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Opaque or underspecified types such as `ChanId` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `StdChans` and touches representative entry points such as `StdInChan, StdOutChan, StdErrChan, NullChan, InChan, ...`.
