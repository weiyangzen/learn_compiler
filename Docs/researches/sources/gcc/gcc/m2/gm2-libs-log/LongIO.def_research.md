# Research: sources/gcc/gcc/m2/gm2-libs-log/LongIO.def

## Purpose
`LongIO` exists to a Logitech-3.0 compatible library for GNU Modula-2.

## Important APIs/data structures
- qualified export surface includes Done, ReadLongInt, WriteLongInt.
- Module state exposed through variables: `Done`.
- Procedure/API entry points: `ReadLongInt`, `WriteLongInt`.

## Control flow
- The interface is organized in source order around `ReadLongInt, WriteLongInt`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `LongIO` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- External code binds to the interface through `ReadLongInt, WriteLongInt` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `LongIO` and touches representative entry points such as `ReadLongInt, WriteLongInt`.
