# Research: sources/gcc/gcc/m2/mc-boot/GmcPrintf.cc

## Purpose
`GmcPrintf.cc` provides mc-boot's small formatted-output layer. It wraps `FormatStrings_Sprintf*` helpers, writes to `FIO_File` or standard output, and adds a Modula-2-specific `%a` convention for turning `nameKey_Name` values into printable strings.

## Important APIs/Data Structures
- Public APIs: `mcPrintf_printf0..4` and `mcPrintf_fprintf0..4`.
- Internal helpers: `isDigit`, `cast`, and `TranslateNameToCharStar`.
- `TranslateNameToCharStar` rewrites the nth `%a` in a format string to `%s`; `cast` then interprets the corresponding raw bytes as a `nameKey_Name`.

## Control Flow
The `printf*` family copies incoming unbounded arrays and delegates to the matching `fprintf*` variant using `FIO_StdOut`. Each `fprintf*` wrapper materializes a `DynamicStrings_String` format template, optionally rewrites one or more `%a` placeholders, dispatches to `FormatStrings_SprintfN`, and streams the result through `SFIO_WriteS`. Multi-argument paths compute a bitmask describing which operands were translated from `nameKey_Name` to strings.

## Dependencies
Key dependencies are `GFormatStrings` for actual formatting, `GDynamicStrings`/`GSFIO`/`GFIO` for string and file output, `GnameKey` for symbol-name lookup, `GStrLib` for format scanning, and `GM2RTS` for fatal halts on impossible states.

## Integration Points
Many other mc-boot modules use this file for consistent stdout/stderr formatting, including options/help output, quiet-mode wrappers, and preprocessing diagnostics. The `%a` handling makes it convenient for semantic phases to print symbol names without explicit conversion.

## Risks
The formatter only supports up to four arguments, which hard-limits callers. `TranslateNameToCharStar` performs a simple left-to-right `%` count and does not appear to treat `%%` specially, so some format strings could be miscounted. The raw byte-casting approach depends on exact operand sizes; mismatches call `M2RTS_HALT` instead of returning errors.

## Test/Build Signals
The file is generated and exposes `_M2_mcPrintf_init/_fini`, both empty. There are no embedded tests; practical signals are snapshot tests for `%a` replacement, mixed translated and untranslated operands, and correct file/stdout routing.
