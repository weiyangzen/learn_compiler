# Research: sources/gcc/gcc/m2/pge-boot/GNumberIO.h

## Purpose
This header declares bootstrap numeric I/O and string-conversion helpers for cardinal, integer, hexadecimal, octal, and binary representations.

## Important APIs/data structures
- Read/write pairs: `ReadCard`/`WriteCard`, `ReadHex`/`WriteHex`, `ReadInt`/`WriteInt`, `ReadOct`/`WriteOct`, and `ReadBin`/`WriteBin`.
- Conversion pairs between strings and numbers: `CardToStr`, `StrToCard`, `HexToStr`, `StrToHex`, `IntToStr`, `StrToInt`, `OctToStr`, `StrToOct`, `BinToStr`, and `StrToBin`.
- Signed parsing helpers `StrToBinInt`, `StrToHexInt`, and `StrToOctInt`.

## Control flow
The API is organized around two layers: direct interactive/string I/O helpers and pure conversion helpers that can be reused by other runtime code. Callers are expected to allocate the target output buffer for the `*ToStr` routines.

## Dependencies
- `stdbool.h`

## Integration points
- `GM2RTS` uses `CardToStr` while formatting error locations.
- Output and parser-adjacent code can use this interface to avoid depending on `printf`.

## Risks
- The header does not document overflow behavior, accepted prefixes, or lowercase/uppercase parsing rules.
- Output buffer sizing is entirely the caller's responsibility.

## Test/build signals
- The wide API surface suggests coverage should include all supported radices and both I/O and pure-conversion entry points.
- The bootstrap runtime uses this header to avoid depending on heavier C formatting functions, so regression risk is higher than the simple surface suggests.
