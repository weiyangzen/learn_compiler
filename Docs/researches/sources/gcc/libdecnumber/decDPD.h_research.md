# Research: sources/gcc/libdecnumber/decDPD.h

## Purpose
`decDPD.h` packages the conversion lookup tables used to translate between Binary Coded Decimal representations, Densely Packed Decimal encodings, small binary integers, and digit-character forms. It is the table backbone for fast decimal format packing and unpacking.

## Important APIs/Data Structures
The file exports conditionally compiled constant arrays rather than functions. The important tables are `BCD2DPD`, `BIN2DPD`, `BIN2CHAR`, `BIN2BCD8`, `DPD2BCD`, `DPD2BIN`, `DPD2BINK`, `DPD2BINM`, and `DPD2BCD8`. Their element types and dimensions are fixed in the header comments and declarations, for example `BCD2DPD[2458]`, `DPD2BIN[1024]`, and `BIN2CHAR[4001]`.

The design uses feature macros such as `DEC_BCD2DPD`, `DEC_DPD2BCD`, `DEC_BIN2DPD`, `DEC_DPD2BIN`, `DEC_DPD2BINK`, `DEC_DPD2BINM`, `DEC_BIN2CHAR`, `DEC_DPD2BCD8`, and `DEC_BIN2BCD8` to include only the specific tables needed by a translation unit.

## Control Flow
There is no runtime control flow in the usual sense because the file contains generated constants. The operational flow is entirely in the preprocessor:

- The top-level include pulls in `decDPDSymbols.h` first so table names can be remapped for libgcc builds.
- Each table block is guarded by a `DEC_*` selector macro and a second one-shot guard such as `DECBCD2DPD` or `DECDPD2BIN`.
- If a selector macro is enabled with value `1`, the corresponding `const` array is emitted into the translation unit.
- If a selector macro is absent, the array is not compiled in, reducing object size.

The header comment explicitly says the file is automatically generated and must not be edited manually.

## Dependencies
The direct dependency is `decDPDSymbols.h` for symbol remapping. The table declarations also implicitly depend on fixed-width integer types such as `uint8_t`, `uint16_t`, and `uint32_t` already being available through the includer’s context. Consumers elsewhere in the decimal library depend on the table layout contracts described in the comments.

## Integration Points
This header is an optimization component for decimal pack/unpack code. Fixed-size decimal formats such as decimal32, decimal64, and decimal128 style code paths can include it with only the required table macros enabled. The symbol remapping path also integrates it into libgcc without changing the table source itself.

## Risks
Because the file is generated, manual edits would be fragile and likely lost. Multiple translation units that enable different table sets are expected, but any unit that forgets to define the needed selector macro will compile without the required table. Since the tables encode format-critical conversions, corruption or mismatch would create silent numeric misencoding rather than obvious type errors. The file’s size also makes it a build-footprint concern if callers enable more tables than necessary.

## Test/Build Signals
The comments provide strong build guidance: define only the required `DEC_*` selector before inclusion. The generated-date note and “do not edit” warning are maintenance signals. There are no direct tests here, so validation is implied through higher-level conversion and arithmetic tests that depend on exact DPD/BCD round trips.
