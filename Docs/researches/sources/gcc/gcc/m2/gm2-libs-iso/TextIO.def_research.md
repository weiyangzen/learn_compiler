# Research: sources/gcc/gcc/m2/gm2-libs-iso/TextIO.def

## Purpose
`TextIO` exists to input and output of character and string types over specified channels. The read result is of the type IOConsts.ReadResults.

## Important APIs/data structures
- Procedure/API entry points: `ReadChar`, `ReadRestLine`, `ReadString`, `ReadToken`, `SkipLine`, `WriteChar`, `WriteLn`, `WriteString`.
- Source comments highlight: `SkipLine` Removes successive items from the input stream cid up to and including the next line mark, or until the end of input is reached. The read result is set to the value allRight, or endOfInput.; `WriteLn` Writes a line mark to the output stream cid..

## Control flow
- The interface is organized in source order around `ReadChar, ReadRestLine, ReadString, ReadToken, SkipLine, WriteChar, WriteLn, WriteString`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `SkipLine, WriteLn` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `IOChan`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `TextIO` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- Its integration edges are visible in the imported types and modules: `IOChan`.
- External code binds to the interface through `ReadChar, ReadRestLine, ReadString, ReadToken, SkipLine, WriteChar, WriteLn, WriteString` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `TextIO` and touches representative entry points such as `ReadChar, ReadRestLine, ReadString, ReadToken, SkipLine, ...`.
