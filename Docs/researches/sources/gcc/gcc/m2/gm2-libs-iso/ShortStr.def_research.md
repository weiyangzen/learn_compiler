# Research: sources/gcc/gcc/m2/gm2-libs-iso/ShortStr.def

## Purpose
`ShortStr` exists to sHORTREAL/string conversions.

## Important APIs/data structures
- Type layer: `ConvResults`.
- Procedure/API entry points: `StrToReal`, `RealToFloat`, `RealToEng`, `RealToFixed`, `RealToStr`.

## Control flow
- The interface is organized in source order around `StrToReal, RealToFloat, RealToEng, RealToFixed, RealToStr`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.

## Dependencies
- Declared module dependencies: `ConvTypes`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `ShortStr` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.
- Its integration edges are visible in the imported types and modules: `ConvTypes`.
- External code binds to the interface through `StrToReal, RealToFloat, RealToEng, RealToFixed, RealToStr` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.
- Opaque or underspecified types such as `ConvResults` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `ShortStr` and touches representative entry points such as `StrToReal, RealToFloat, RealToEng, RealToFixed, RealToStr`.
