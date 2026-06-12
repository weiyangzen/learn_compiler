# Research: sources/gcc/gcc/m2/gm2-libs-log/FileSystem.def

## Purpose
`FileSystem` exists to use this module sparingly, FIO or the ISO file modules have a much cleaner interface.

## Important APIs/data structures
- Type layer: `File, END, Flag, FlagSet, Response, Command`.
- Procedure/API entry points: `Create`, `Close`, `Lookup`, `Rename`, `Delete`, `ReadWord`, `WriteWord`, `ReadChar`, ....
- Source comments highlight: `Create` Close - closes an open file.; `Close` Lookup - looks for a file, filename. If the file is found then, f, is opened. If it is not found and, newFile, is TRUE then a new file is created and attached to, f. If, newFile, is FALSE and no file was found then f.res is set to notdone.; `Again` SetRead - puts the file, f, into the read state. The file position is unchanged.; `SetRead` SetWrite - puts the file, f, into the write state. The file position is unchanged..

## Control flow
- The interface is organized in source order around `Create, Close, Lookup, Rename, Delete, ReadWord, WriteWord, ReadChar, WriteChar, ReadByte, ...`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `Create, Close, Again, SetRead, SetWrite, SetModify, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `FIO, SYSTEM (WORD, BYTE, ADDRESS), DynamicStrings (String)`.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `FileSystem` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- Its integration edges are visible in the imported types and modules: `FIO, SYSTEM (WORD, BYTE, ADDRESS), DynamicStrings (String)`.
- External code binds to the interface through `Create, Close, Lookup, Rename, Delete, ReadWord, WriteWord, ReadChar, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Opaque or underspecified types such as `File, END, Flag, FlagSet, Response, Command` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `FileSystem` and touches representative entry points such as `Create, Close, Lookup, Rename, Delete, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
