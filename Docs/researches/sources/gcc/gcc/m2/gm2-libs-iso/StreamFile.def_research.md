# Research: sources/gcc/gcc/m2/gm2-libs-iso/StreamFile.def

## Purpose
`StreamFile` exists to independent sequential data streams.

## Important APIs/data structures
- Type layer: `ChanId, FlagSet, OpenResults`.
- Constant surface: `read, write, old, text, raw`.
- Procedure/API entry points: `Open`, `IsStreamFile`, `Close`.
- Source comments highlight: `IsStreamFile` Tests if the channel identified by cid is open to a sequential stream.; `Close` If the channel identified by cid is not open to a sequential stream, the exception wrongDevice is raised; otherwise closes the channel, and assigns the value identifying the invalid channel to cid..

## Control flow
- The interface is organized in source order around `Open, IsStreamFile, Close`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `IsStreamFile, Close` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `IOChan, ChanConsts`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `StreamFile` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- Its integration edges are visible in the imported types and modules: `IOChan, ChanConsts`.
- External code binds to the interface through `Open, IsStreamFile, Close` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Opaque or underspecified types such as `ChanId, FlagSet, OpenResults` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `StreamFile` and touches representative entry points such as `Open, IsStreamFile, Close`.
