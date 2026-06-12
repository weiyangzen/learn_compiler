# Research: sources/cmake/Source/kwsys/FStream.cxx

## Purpose
`FStream.cxx` provides BOM detection for input streams in the KWSys `FStream` namespace. Its job is to peek at the beginning of a stream, recognize common Unicode byte-order marks, and leave the stream positioned correctly for downstream consumers.

## Important APIs/Data Structures
- `FStream::ReadBOM(std::istream& in)`: returns a `BOM` enum value such as `BOM_None`, `BOM_UTF8`, `BOM_UTF16BE`, `BOM_UTF16LE`, `BOM_UTF32BE`, or `BOM_UTF32LE`.
- Internal temporary buffer `unsigned char bom[4]` stores the probed prefix bytes.

## Control Flow
- If the stream is not initially good, return `BOM_None`.
- Record the original stream position with `tellg()`.
- Read the first two bytes and bail out cleanly if that fails.
- Match known leading patterns:
- `EF BB BF` for UTF-8;
- `FE FF` for UTF-16 big-endian;
- `00 00 FE FF` for UTF-32 big-endian;
- `FF FE 00 00` for UTF-32 little-endian;
- `FF FE` without the extra zeros for UTF-16 little-endian.
- If no complete BOM matches, clear stream error flags, seek back to the original position, and return `BOM_None`.
- For UTF-16LE fallback, the code seeks back from the 4-byte probe to just after the initial 2-byte BOM once it knows the stream is not UTF-32LE.

## Dependencies
- Uses standard C++ iostreams only plus the generated `FStream.hxx` header.
- No platform-specific code or heap allocation.

## Integration Points
- Intended for higher-level file readers that need to decide how to interpret file encoding without consuming arbitrary bytes permanently.
- Can be paired with KWSys file-stream wrappers and text-processing utilities that need BOM-aware reading.

## Risks
- The function relies on `tellg()`/`seekg()` working; non-seekable streams may not behave as expected.
- It only recognizes BOMs, not full encoding validity, so BOM-less UTF-8/UTF-16 files still require external interpretation rules.
- Stream-state restoration is careful but still depends on caller-provided stream objects supporting the needed operations.

## Test/Build Signals
- Direct tests should cover each supported BOM, no-BOM files, short files, and non-good streams.
- Because the logic is small and deterministic, regressions are likely to be immediately visible in unit tests rather than only through integration failures.
