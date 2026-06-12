# Research: sources/gcc/gcc/m2/mc-boot/GFpuIO.cc

## Purpose
`GFpuIO.cc` implements numeric text I/O helpers for `REAL`, `LONGREAL`, and `LONGINT` values. It bridges console/string I/O with `DynamicStrings`-based numeric conversion utilities.

## Important APIs/data structures
- Exports read/write/string-conversion APIs for real numbers: `FpuIO_ReadReal`, `FpuIO_WriteReal`, `FpuIO_StrToReal`, `FpuIO_RealToStr`, `FpuIO_ReadLongReal`, `FpuIO_WriteLongReal`, `FpuIO_StrToLongReal`, `FpuIO_LongRealToStr`.
- Exports analogous `LONGINT` helpers: `FpuIO_ReadLongInt`, `FpuIO_WriteLongInt`, `FpuIO_StrToLongInt`, `FpuIO_LongIntToStr`.
- Uses a fixed local buffer size `MaxLineLength` of 100 characters for terminal/string staging.
- The implementation has no persistent module-owned data structures; all work is done through stack buffers and temporary `DynamicStrings_String` values.

## Control flow
- Read routines (`FpuIO_ReadReal`, `FpuIO_ReadLongReal`, `FpuIO_ReadLongInt`) read a line via `StrIO_ReadString` into a fixed buffer, then delegate to the corresponding `StrTo...` converter.
- Write routines convert the numeric value into a string buffer with `...ToStr`, then emit it with `StrIO_WriteString`.
- `FpuIO_StrToReal` is a thin adapter that parses as `LONGREAL` first and casts back to `double`.
- `FpuIO_StrToLongReal` and `FpuIO_StrToLongInt` construct a `DynamicStrings_String`, call `StringConvert_StringToLongreal` or `StringConvert_StringToLongInteger`, and release the temporary string afterward.
- `FpuIO_RealToStr` similarly widens to `long double` and reuses `FpuIO_LongRealToStr`.
- Init and fini hooks are empty.

## Dependencies
- `GStrIO` handles console-oriented string reads and writes.
- `GDynamicStrings` and `GStringConvert` implement owned-string creation and numeric parsing/formatting.
- `GStrLib` and `GASCII` are included as part of the generated environment, though the visible conversion path is primarily `DynamicStrings`-based.

## Integration points
- This file provides the numeric formatting/parsing layer that higher-level Modula-2 text I/O modules can call instead of dealing with `StringConvert` directly.
- Console-facing code routes through `GStrIO`, so this module sits between text terminals/files and numeric conversion routines.

## Risks
- Fixed `MaxLineLength` means exceptionally long numeric input strings are truncated before parsing.
- The `found` flag returned by `StringConvert_StringToLongreal` and `StringConvert_StringToLongInteger` is computed but ignored, so parse failures may collapse to whatever sentinel or partial value those routines return.
- Conversion semantics depend heavily on the behavior of `StringConvert`; this file adds little validation on top.

## Test/build signals
- The implementation is thin and mostly adapter code, so useful tests would focus on round-tripping representative numeric strings, width handling, and overflow/invalid-input cases.
- Empty init/fini hooks and lack of global state indicate this module builds as a pure library component inside the runtime.
