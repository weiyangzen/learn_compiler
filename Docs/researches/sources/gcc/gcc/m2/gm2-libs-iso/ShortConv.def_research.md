# Research: sources/gcc/gcc/m2/gm2-libs-iso/ShortConv.def

## Purpose
`ShortConv` exists to shortStr.mod provides low level SHORTREAL/string conversions.

## Important APIs/data structures
- Type layer: `ConvResults`.
- Procedure/API entry points: `ScanReal`, `FormatReal`, `ValueReal`, `LengthFloatReal`, `LengthEngReal`, `LengthFixedReal`, `IsRConvException`.
- Source comments highlight: `FormatReal` Returns the format of the string value for conversion to LONGREAL.; `ValueReal` Returns the value corresponding to the real number string value str if str is well-formed; otherwise raises the ShortConv exception.; `IsRConvException` Returns TRUE if the current coroutine is in the exceptional execution state because of the raising of an exception in a routine from this module; otherwise returns FALSE..

## Control flow
- The interface is organized in source order around `ScanReal, FormatReal, ValueReal, LengthFloatReal, LengthEngReal, LengthFixedReal, IsRConvException`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `FormatReal, ValueReal, IsRConvException` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `ConvTypes`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `ShortConv` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.
- Its integration edges are visible in the imported types and modules: `ConvTypes`.
- External code binds to the interface through `ScanReal, FormatReal, ValueReal, LengthFloatReal, LengthEngReal, LengthFixedReal, IsRConvException` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.
- Opaque or underspecified types such as `ConvResults` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `ShortConv` and touches representative entry points such as `ScanReal, FormatReal, ValueReal, LengthFloatReal, LengthEngReal, ...`.
