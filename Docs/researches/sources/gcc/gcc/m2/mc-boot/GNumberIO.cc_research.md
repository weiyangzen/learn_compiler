# Research: sources/gcc/gcc/m2/mc-boot/GNumberIO.cc

## Purpose
`GNumberIO.cc` implements text I/O and string conversion for cardinal, integer, hexadecimal, octal, and binary values. It is the formatting/parsing layer used by other runtime utilities when they need human-readable numbers.

## Important APIs/Data Structures
The exported surface includes `Read*`, `Write*`, `*ToStr`, and `StrTo*` variants for decimal, hex, octal, and binary values. The implementation uses fixed compile-time limits such as `MaxLineLength`, `MaxDigits`, `MaxHexDigits`, `MaxOctDigits`, and `MaxBits`, plus temporary local arrays as scratch buffers.

## Control Flow
The `Read*` functions call `StrIO_ReadString` and then parse. The `Write*` functions format into a local buffer and forward to `StrIO_WriteString`. Formatting routines repeatedly divide the number into a temporary digit buffer, then emit padding plus digits. Parsing routines strip leading spaces with `StrLib_StrRemoveWhitePrefix`, scan until the first valid digit or sign, and then accumulate while subsequent characters stay valid for the base. Fatal size overruns trigger `M2RTS_HALT`.

## Dependencies
The file depends on `GASCII`, `GStrIO`, `GStrLib`, and `GM2RTS`. Those dependencies provide character constants, line input/output, string trimming, and fatal termination.

## Integration Points
`GPushBackInput.cc` uses `NumberIO_WriteCard` for diagnostics. Any generated runtime code that implements `READCARD`, `WRITEINT`, or string conversions for base-specific literals can route through this module.

## Risks
Parsing is permissive: it skips junk until the first valid digit and stops silently at the first invalid trailing character. There is no overflow detection. Hex parsing only accepts uppercase `A`-`F`. Signed parsing toggles negativity on each leading `-`, so multiple dashes change the result rather than rejecting input. The fixed digit limits are also hardcoded assumptions about target integer sizes.

## Test/Build Signals
The module has empty init/fini hooks and no built-in assertions beyond size checks. Useful validation targets are round-trip conversions, malformed prefix/suffix handling, lowercase hex rejection, and boundary values near `unsigned int`/`int` overflow.
