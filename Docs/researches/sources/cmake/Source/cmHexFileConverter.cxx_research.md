# Research: sources/cmake/Source/cmHexFileConverter.cxx

## Purpose
Implements a narrow utility that detects Intel HEX and Motorola S-record text files and converts them into flat binary output. The logic is deliberately lightweight and line-oriented, aimed at simple build-time conversions rather than full validation of every format rule.

## Important APIs/Data Structures
- `DetermineFileType(...)`: peeks at the first line, checks framing/length/hex-digit constraints, and classifies input as `Binary`, `IntelHex`, or `MotorolaSrec`.
- `TryConvert(...)`: opens input/output files, re-detects type, and converts line by line until completion or the first failure.
- Internal helpers:
  - `ChompStrlen(...)` strips trailing CR/LF when measuring line length.
  - `OutputBin(...)` converts pairs of hex characters into bytes and writes them to the output stream.
  - `ConvertMotorolaSrecLine(...)` and `ConvertIntelHexLine(...)` validate a record type enough to identify data payload regions and then emit payload bytes while ignoring checksum and non-data records.

## Control Flow
`TryConvert()` starts by calling `DetermineFileType()`. If the file looks binary or unreadable, the conversion stops immediately with `false`. For recognized text-hex formats, it opens both files and loops over `fgets()` lines. Each line is dispatched to the format-specific converter, and the loop aborts on the first invalid line or write failure.

The per-line converters enforce coarse structural checks: minimum/maximum line length, expected prefix character, expected parity of line length, and allowed record types. Data records compute a format-specific payload start offset, skip checksum bytes at the end, and hand the interior hex pairs to `OutputBin()`. Extended-address and other non-data record types are accepted but ignored.

## Dependencies
- Standard C stdio/string routines for low-level file and parsing work.
- `cmsys::SystemTools::Fopen` and `cmSystemTools` wrappers for portable file opening.
- `cmsysString_isxdigit` for character-class validation.

## Integration Points
- Exposes a simple boolean conversion interface suitable for build rules or firmware-related helper commands elsewhere in CMake.
- The enum declared in the header gives callers a cheap preflight path if they need detection without conversion.

## Risks
- The implementation does not verify checksums or reconstruct absolute addresses; it simply concatenates data payload bytes. That is sufficient for some workflows but can mis-handle sparse-addressed records or malformed inputs that still satisfy superficial syntax.
- `ChompStrlen()` assumes a non-empty string once called on a line buffer; empty-line edge cases rely on surrounding callers to reject them via length checks.
- On conversion failure after opening the output file, the partial output file remains on disk.

## Test/Build Signals
- Return values provide clear success/failure signals for integration tests.
- Good coverage should include valid Intel HEX/SREC examples, unsupported record types, odd/even length violations, non-hex characters, unreadable files, and partial-write failure behavior.
