# Research: sources/gcc/gcc/m2/mc-boot/GStringConvert.cc

## Purpose
This generated implementation backs GNU Modula-2 string and numeric conversion routines for integers, cardinals, long variants, and floating-point values. It also provides decimal-place and significant-figure post-processing on `DynamicStrings_String`.

## Important APIs/Data Structures
`StringConvert_IntegerToString`, `StringConvert_CardinalToString`, `StringConvert_LongIntegerToString`, `StringConvert_LongCardinalToString`, and `StringConvert_ShortCardinalToString` recursively format values in arbitrary bases with width, padding, and hex-case controls. `StringConvert_StringToInteger`, `StringConvert_StringToCardinal`, `StringConvert_StringToLongInteger`, `StringConvert_StringToLongCardinal`, `StringConvert_StringToShortCardinal`, and `StringConvert_StringToLongreal` parse strings after trimming leading whitespace. Helper routines include digit validators, `carryOne`, `doDecimalPlaces`, `doSigFig`, and `StringConvert_LongrealToString`. The dominant data type is `DynamicStrings_String`, with ownership managed through `DynamicStrings_Mark`, `Dup`, `Slice`, `ConCat`, and `KillString`.

## Control Flow
Integer-formatting routines recurse on quotient and remainder until a single digit remains, then prepend sign and left-padding. Integer parsers strip a sign prefix, scan valid digits while updating an accumulator, set `*found` when at least one valid digit is consumed, and clamp signed results to `INT_MAX` or `LONG_MAX` bounds. Floating-point parsing delegates to `ldtoa_strtold`; floating-point formatting delegates to `ldtoa_ldtoa`, then reconstructs a decimal point, pads or truncates fractional digits, and optionally re-rounds through `StringConvert_ToDecimalPlaces`. `ToDecimalPlaces` and `ToSigFig` assert that the string starts with a digit or `.`, then use string surgery plus `carryOne` to round decimal text in-place.

## Dependencies
The file depends on `GDynamicStrings.h` for managed string operations, `Gldtoa.h` and `Gdtoa.h` for floating conversion, `GM2RTS.h` for halt and error reporting, `Glibc.h` and `Glibm.h` for libc/math helpers, and `GSYSTEM.h` for runtime type definitions. It includes `config.h` and `system.h` like the other generated runtime units.

## Integration Points
This module is a low-level runtime utility likely shared by compiled Modula-2 code that needs text I/O, numeric parsing, or formatting. The `_M2_StringConvert_init` and `_M2_StringConvert_fini` entry points match the runtime module lifecycle used across `mc-boot`. Public declarations are mirrored in `GStringConvert.h`, and all exported symbols use `extern "C"` for C linkage.

## Risks
Several implementation details deserve attention. `IsDecimalDigitValidLong`, `IsHexidecimalDigitValidLong`, `IsDecimalDigitValidShort`, and `IsHexidecimalDigitValidShort` update accumulators with `value *= (base + digit)` instead of `value = value * base + digit`, which would mis-parse multi-digit long and short cardinal values. `StringConvert_LongrealToString` leaves `maxprecision` uninitialized when `TotalWidth != 0` but later branches on it. `rtos` and `lrtos` are stubbed with `M2RTS_HALT(-1)` and would crash if ever wired in. `IsHexidecimalDigitValid` and its long/short variants use an uppercase bound check based on `'F'` in the condition and `'A'` in the assignment, which is suspicious and worth validating. Parsing code does not report overflow except by saturation/clamping, so callers cannot distinguish truncation from exact conversion.

## Test/Build Signals
The banner says the file is auto-generated from `StringConvert.mod`, so direct edits would be overwritten by regeneration. The presence of `_M2_StringConvert_init/_fini`, `extern "C"` exports, and GCC runtime headers shows it is built as part of the GNU Modula-2 runtime rather than as an isolated library. No file-local tests are present; the strongest signals are assertion calls through `M2RTS_ErrorMessage`, hard halts in unused stubs, and deterministic helper structure that should be covered by runtime conversion tests elsewhere.
