# Research: sources/gcc/gcc/m2/gm2-libs-iso/ProgramArgs.def

## Purpose
`ProgramArgs` exists to access to program arguments.

## Important APIs/data structures
- Type layer: `ChanId`.
- Procedure/API entry points: `ArgChan`, `IsArgPresent`, `NextArg`.
- Source comments highlight: `ArgChan` Returns a value that identifies a channel for reading program arguments; `IsArgPresent` Tests if there is a current argument to read from. If not, read <= IOChan.CurrentFlags() will be FALSE, and attempting to read from the argument channel will raise the exception notAvailable.; `NextArg` If there is another argument, causes subsequent input from the argument device to come from the start of the next argument. Otherwise there is no argument to read from, and a call of IsArgPresent will return FALSE..

## Control flow
- The interface is organized in source order around `ArgChan, IsArgPresent, NextArg`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `ArgChan, IsArgPresent, NextArg` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `IOChan`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `ProgramArgs` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.
- Its integration edges are visible in the imported types and modules: `IOChan`.
- External code binds to the interface through `ArgChan, IsArgPresent, NextArg` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.
- Opaque or underspecified types such as `ChanId` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `ProgramArgs` and touches representative entry points such as `ArgChan, IsArgPresent, NextArg`.
