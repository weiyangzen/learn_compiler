# Research: sources/gcc/gcc/m2/gm2-libs/ARRAYOFCHAR.def

## Purpose
`ARRAYOFCHAR` exists to output procedures for the ARRAY OF CHAR datatype.

## Important APIs/data structures
- Procedure/API entry points: `Write`, `WriteLn`.

## Control flow
- The interface is organized in source order around `Write, WriteLn`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.

## Dependencies
- Declared module dependencies: `FIO (File)`.
- Placement under `gm2-libs` suggests it is a general GNU Modula-2 support module used outside the strict ISO compatibility layer.

## Integration points
- `ARRAYOFCHAR` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.
- Its integration edges are visible in the imported types and modules: `FIO (File)`.
- External code binds to the interface through `Write, WriteLn` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `ARRAYOFCHAR` and touches representative entry points such as `Write, WriteLn`.
