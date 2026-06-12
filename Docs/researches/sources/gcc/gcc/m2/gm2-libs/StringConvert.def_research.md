# Research: sources/gcc/gcc/m2/gm2-libs/StringConvert.def

## Purpose

Dynamic-string numeric conversion library that formats signed and unsigned integers across several widths and bases, parses numeric strings back into machine values, and formats/parses floating-point values.

## Important APIs/Data Structures

- `IntegerToString`, `LongIntegerToString`, `CardinalToString`, `LongCardinalToString`, and `ShortCardinalToString` format integer values with width, padding, base, and case controls.
- `StringToInteger`, `StringToLongInteger`, `StringToCardinal`, `StringToLongCardinal`, and `StringToShortCardinal` parse strings and return a `found` flag for validity.
- `stoi`, `itos`, `ctos`, `stoc`, `hstoi`, `ostoi`, `bstoi`, `hstoc`, `ostoc`, and `bstoc` are convenience wrappers for common decimal, hex, octal, and binary conversions.
- `StringToLongreal`, `LongrealToString`, `stor`, and `stolr` cover floating-point parsing and formatting.
- `ToSigFig` and `ToDecimalPlaces` post-process formatted strings for presentation-level precision control.

## Control Flow

Most call paths are straightforward format-or-parse flows: formatting functions take numeric inputs plus width/padding/base controls and return `DynamicStrings.String`, while parsing functions consume a `String`, stop at invalid digits, and signal success through an out parameter when available. Convenience wrappers like `stoi`, `ctos`, `stor`, and `stolr` sit on top of the base conversions.

## Dependencies

- `FROM DynamicStrings IMPORT String ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.

## Risks

- Parsing semantics depend on a `found` flag for many APIs, but the shorthand wrappers omit that signal and therefore likely collapse malformed-input handling into default values or exceptions in the implementation.
- Base-sensitive conversions span signed, unsigned, and multiple width classes, so edge cases around overflow, sign extension, and lowercase versus uppercase hexadecimal formatting are easy to mishandle.
- Floating-point formatting uses total-width and fraction-width arguments, which are prone to truncation, rounding, and locale-sensitive expectations.

## Test/Build Signals

This interface is rich in deterministic conversion contracts, so build confidence should come from table-driven tests covering whitespace, invalid trailing characters, base boundaries, width/padding combinations, and floating-point round-trip behavior.
