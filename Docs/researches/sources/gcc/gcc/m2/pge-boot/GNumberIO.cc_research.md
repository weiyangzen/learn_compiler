# Research: sources/gcc/gcc/m2/pge-boot/GNumberIO.cc

## Purpose
This file implements numeric parsing and formatting primitives for the bootstrap runtime. It covers decimal, hexadecimal, octal, and binary conversions, plus convenience wrappers that read from or write to string-based I/O.

## Important APIs/data structures
- Constants `MaxLineLength`, `MaxDigits`, `MaxHexDigits`, `MaxOctDigits`, and `MaxBits` bound temporary buffer sizes.
- `Read*` functions use `StrIO_ReadString` and then delegate to the corresponding `StrTo*` parser.
- `Write*` functions format into a fixed buffer and pass the result to `StrIO_WriteString`.
- `*ToStr` routines format numbers manually using repeated division and temporary digit arrays.
- `StrTo*` and `StrTo*Int` parsers scan strings character by character and accumulate the numeric result.

## Control flow
- Output formatting functions repeatedly divide the source value by the target radix, store digits in reverse order, then emit left padding and digits into the caller's buffer.
- Decimal signed formatting handles negative integers by converting through `abs(x + 1) + 1` to avoid overflow on the minimum negative value.
- Parsers first remove leading whitespace, then skip forward until they find a character valid for the target radix, and then accumulate digits until an invalid character ends the parse.
- Buffer-limit violations are treated as fatal bootstrap errors via `M2RTS_HALT`.

## Dependencies
- `GASCII.h`
- `GStrIO.h` and `GStrLib.h`
- `GM2RTS.h`
- C `stdlib.h` for `abs`

## Integration points
- `GM2RTS` and `GPushBackInput` use these conversions while formatting diagnostics.
- Any bootstrap parser code can reuse the radix-specific `StrTo*` helpers without invoking libc scanners.

## Risks
- Overflow is not checked during accumulation, so out-of-range inputs silently wrap in the target integer type.
- Hex parsing accepts only uppercase `A`-`F`, not lowercase.
- The parsers skip arbitrary leading non-digit/non-radix characters until the first valid digit, which is permissive and may hide malformed input.
- Fixed-size output limits are compile-time constants; very large host integer widths would require adjusting those constants.

## Test/build signals
- This implementation is intentionally libc-light and deterministic, which makes it suitable for bootstrap but raises the importance of direct conversion tests.
- The explicit fatal messages for `MaxDigits` and `MaxBits` indicate expected stress points.
- The generated code structure maps cleanly back to `NumberIO.mod`, which is useful when validating parser semantics against source comments.
