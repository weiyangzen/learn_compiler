# Research: sources/gcc/gcc/m2/gm2-libs-iso/STextIO.def

## Purpose
`STextIO` exists to input and output of character and string types over default channels. The read result is of the type IOConsts.ReadResults.

## Important APIs/data structures
- Procedure/API entry points: `ReadChar`, `ReadRestLine`, `ReadString`, `ReadToken`, `SkipLine`, `WriteChar`, `WriteLn`, `WriteString`.
- Source comments highlight: `ReadChar` If possible, removes a character from the default input stream, and assigns the corresponding value to ch. The read result is set to allRight, endOfLine or endOfInput.; `ReadRestLine` Removes any remaining characters from the default input stream before the next line mark, copying to s as many as can be accommodated as a string value. The read result is set to the value allRight, outOfRange, endOfLine, or endOfInput.; `ReadString` Removes only those characters from the default input stream before the next line mark that can be accommodated in s as a string value, and copies them to s. The read result is set to the value allRight, endOfLine, or endOfInput.; `ReadToken` Skips leading spaces, and then removes characters from the default input stream before the next space or line mark, copying to s as many as can be accommodated as a string value. The read result is set to the value allRight, outOfRange, endOfLine, or endOfInput..

## Control flow
- The interface is organized in source order around `ReadChar, ReadRestLine, ReadString, ReadToken, SkipLine, WriteChar, WriteLn, WriteString`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `ReadChar, ReadRestLine, ReadString, ReadToken, SkipLine, WriteChar, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `STextIO` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- External code binds to the interface through `ReadChar, ReadRestLine, ReadString, ReadToken, SkipLine, WriteChar, WriteLn, WriteString` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- A basic regression harness would at minimum compile a client that imports `STextIO` and touches representative entry points such as `ReadChar, ReadRestLine, ReadString, ReadToken, SkipLine, ...`.
