# Research: sources/gcc/gcc/m2/gm2-libs-log/CardinalIO.def

## Purpose
`CardinalIO` exists to a PIM and Logitech compatible module.

## Important APIs/data structures
- qualified export surface includes Done, ReadCardinal, WriteCardinal, ReadHex, WriteHex, ReadLongCardinal, WriteLongCardinal, ReadLongHex, ....
- Module state exposed through variables: `Done`.
- Procedure/API entry points: `ReadCardinal`, `WriteCardinal`, `ReadHex`, `WriteHex`, `ReadLongCardinal`, `WriteLongCardinal`, `ReadLongHex`, `WriteLongHex`, ....
- Source comments highlight: `ReadCardinal` WriteCardinal - writes the value, c, to the terminal and ensures that at least, n, characters are written. The number will be padded out by preceeding spaces if necessary.; `ReadHex` WriteHex - writes out a CARDINAL, c, in hexadecimal format padding with, n, characters (leading with '0'); `ReadLongCardinal` WriteLongCardinal - writes the value, c, to the terminal and ensures that at least, n, characters are written. The number will be padded out by preceeding spaces if necessary.; `ReadLongHex` WriteLongHex - writes out a LONGCARD, c, in hexadecimal format padding with, n, characters (leading with '0').

## Control flow
- The interface is organized in source order around `ReadCardinal, WriteCardinal, ReadHex, WriteHex, ReadLongCardinal, WriteLongCardinal, ReadLongHex, WriteLongHex, WriteShortCardinal, ReadShortCardinal, ...`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `ReadCardinal, ReadHex, ReadLongCardinal, ReadLongHex, ReadShortCardinal, ReadShortHex` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `CardinalIO` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- External code binds to the interface through `ReadCardinal, WriteCardinal, ReadHex, WriteHex, ReadLongCardinal, WriteLongCardinal, ReadLongHex, WriteLongHex, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `CardinalIO` and touches representative entry points such as `ReadCardinal, WriteCardinal, ReadHex, WriteHex, ReadLongCardinal, ...`.
