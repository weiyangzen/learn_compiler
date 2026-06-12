# Research: sources/gcc/gcc/m2/gm2-libs-iso/SShortWholeIO.def

## Purpose
`SShortWholeIO` exists to input and output of whole numbers in decimal text form over default channels. The read result is of the type IOConsts.ReadResults.

## Important APIs/data structures
- Procedure/API entry points: `ReadInt`, `WriteInt`, `ReadCard`, `WriteCard`.
- Source comments highlight: `ReadInt` Skips leading spaces, and removes any remaining characters from the default input channel that form part of a signed whole number. The value of this number is assigned to int. The read result is set to the value allRight, outOfRange, wrongFormat, endOfLine, or endOfInput.; `ReadCard` Skips leading spaces, and removes any remaining characters from the default input channel that form part of an unsigned whole number. The value of this number is assigned to card. The read result is set to the value allRight, outOfRange, wrongFormat, endOfLine, or endOfInput..

## Control flow
- The interface is organized in source order around `ReadInt, WriteInt, ReadCard, WriteCard`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `ReadInt, ReadCard` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `SShortWholeIO` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- External code binds to the interface through `ReadInt, WriteInt, ReadCard, WriteCard` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `SShortWholeIO` and touches representative entry points such as `ReadInt, WriteInt, ReadCard, WriteCard`.
