# Research: sources/gcc/gcc/m2/gm2-libs-log/Conversions.def

## Purpose
`Conversions` exists to a Logitech-3.0 compatible library.

## Important APIs/data structures
- qualified export surface includes ConvertOctal, ConvertHex, ConvertCardinal, ConvertInteger, ConvertLongInt, ConvertShortInt.
- Procedure/API entry points: `ConvertOctal`, `ConvertHex`, `ConvertCardinal`, `ConvertInteger`, `ConvertLongInt`, `ConvertShortInt`.

## Control flow
- The interface is organized in source order around `ConvertOctal, ConvertHex, ConvertCardinal, ConvertInteger, ConvertLongInt, ConvertShortInt`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `Conversions` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- External code binds to the interface through `ConvertOctal, ConvertHex, ConvertCardinal, ConvertInteger, ConvertLongInt, ConvertShortInt` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `Conversions` and touches representative entry points such as `ConvertOctal, ConvertHex, ConvertCardinal, ConvertInteger, ConvertLongInt, ...`.
