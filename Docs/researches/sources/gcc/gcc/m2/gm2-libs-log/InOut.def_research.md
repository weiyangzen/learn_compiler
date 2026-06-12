# Research: sources/gcc/gcc/m2/gm2-libs-log/InOut.def

## Purpose
`InOut` exists to a compatible PIM [234] InOut module.

## Important APIs/data structures
- qualified export surface includes EOL, Done, termCH, OpenInput, OpenOutput, CloseInput, CloseOutput, Read, ....
- Constant surface: `EOL`.
- Module state exposed through variables: `Done, termCH, n, n, n`.
- Procedure/API entry points: `OpenInput`, `CloseInput`, `OpenOutput`, `CloseOutput`, `Read`, `ReadString`, `WriteString`, `Write`, ....
- Source comments highlight: `OpenInput` CloseInput - closes an opened input file and returns input back to StdIn.; `CloseInput` OpenOutput - reads a string from stdin as the filename for writing. If the filename ends with '.' then it appends the defext extension. The global variable Done is set if all was successful.; `OpenOutput` CloseOutput - closes an opened output file and returns output back to StdOut.; `CloseOutput` Read - reads a single character from the current input file. Done is set to FALSE if end of file is reached or an error occurs..

## Control flow
- The interface is organized in source order around `OpenInput, CloseInput, OpenOutput, CloseOutput, Read, ReadString, WriteString, Write, WriteLn, ReadInt, ...`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `OpenInput, CloseInput, OpenOutput, CloseOutput, Read, ReadString, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `ASCII, DynamicStrings (String)`.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `InOut` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `ASCII, DynamicStrings (String)`.
- External code binds to the interface through `OpenInput, CloseInput, OpenOutput, CloseOutput, Read, ReadString, WriteString, Write, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `InOut` and touches representative entry points such as `OpenInput, CloseInput, OpenOutput, CloseOutput, Read, ...`.
