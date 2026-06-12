# Research: sources/gcc/gcc/m2/gm2-libs-iso/RndFile.def

## Purpose
`RndFile` exists to random access files.

## Important APIs/data structures
- Type layer: `ChanId, FlagSet, OpenResults, FilePos`.
- Constant surface: `read, write, old, text, raw, FilePosSize`.
- Procedure/API entry points: `OpenOld`, `OpenClean`, `IsRndFile`, `IsRndFileException`, `StartPos`, `CurrentPos`, `EndPos`, `NewPos`, ....
- Source comments highlight: `IsRndFile` Tests if the channel identified by cid is open to a random access file.; `IsRndFileException` Returns TRUE if the current coroutine is in the exceptional execution state because of the raising of a RndFile exception; otherwise returns FALSE.; `StartPos` If the channel identified by cid is not open to a random access file, the exception wrongDevice is raised; otherwise returns the position of the start of the file.; `CurrentPos` If the channel identified by cid is not open to a random access file, the exception wrongDevice is raised; otherwise returns the position of the current read/write position..

## Control flow
- The interface is organized in source order around `OpenOld, OpenClean, IsRndFile, IsRndFileException, StartPos, CurrentPos, EndPos, NewPos, SetPos, Close`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `IsRndFile, IsRndFileException, StartPos, CurrentPos, EndPos, Close` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `IOChan, ChanConsts, SYSTEM`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `RndFile` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- Its integration edges are visible in the imported types and modules: `IOChan, ChanConsts, SYSTEM`.
- External code binds to the interface through `OpenOld, OpenClean, IsRndFile, IsRndFileException, StartPos, CurrentPos, EndPos, NewPos, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Opaque or underspecified types such as `ChanId, FlagSet, OpenResults, FilePos` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `RndFile` and touches representative entry points such as `OpenOld, OpenClean, IsRndFile, IsRndFileException, StartPos, ...`.
