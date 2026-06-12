# Research: sources/gcc/gcc/m2/gm2-libs-iso/WholeConv.def

## Purpose
`WholeConv` exists to low-level whole-number/string conversions.

## Important APIs/data structures
- Type layer: `ConvResults, module`.
- Procedure/API entry points: `ScanInt`, `FormatInt`, `ValueInt`, `LengthInt`, `ScanCard`, `FormatCard`, `ValueCard`, `LengthCard`, ....
- Source comments highlight: `FormatInt` Returns the format of the string value for conversion to INTEGER.; `ValueInt` Returns the value corresponding to the signed whole number string value str if str is well-formed; otherwise raises the WholeConv exception.; `LengthInt` Returns the number of characters in the string representation of int.; `FormatCard` Returns the format of the string value for conversion to CARDINAL..

## Control flow
- The interface is organized in source order around `ScanInt, FormatInt, ValueInt, LengthInt, ScanCard, FormatCard, ValueCard, LengthCard, IsWholeConvException`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `FormatInt, ValueInt, LengthInt, FormatCard, ValueCard, LengthCard, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `ConvTypes`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `WholeConv` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.
- Its integration edges are visible in the imported types and modules: `ConvTypes`.
- External code binds to the interface through `ScanInt, FormatInt, ValueInt, LengthInt, ScanCard, FormatCard, ValueCard, LengthCard, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.
- Opaque or underspecified types such as `ConvResults` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `WholeConv` and touches representative entry points such as `ScanInt, FormatInt, ValueInt, LengthInt, ScanCard, ...`.
