# Research: sources/cmake/Source/cm_codecvt.cxx

## Purpose
Implements a `std::codecvt<char, char, mbstate_t>` facet used mainly on Windows to transcode UTF-8 internal text into console or ANSI output encodings.

## Important APIs/Data Structures
- Constructor selects conversion mode from `codecvt_Encoding`.
- Overridden facet methods are `do_always_noconv`, `do_out`, `do_unshift`, `do_max_length`, and `do_encoding`.
- On Windows, the overlaid `State` stored in `mbstate_t` tracks buffered partial UTF-8 codepoints.
- Helper methods `Decode`, `DecodePartial`, and `BufferPartial` implement multibyte-state handling.

## Control Flow
For `None`, `UTF8`, and `UTF8_WITH_BOM`, the facet reports no conversion. For `ANSI` and `ConsoleOutput` on Windows, `do_out` walks the UTF-8 byte stream, validates continuation structure using `cm_utf8_ones`, buffers partial codepoints across calls, decodes complete codepoints to UTF-16 with `MultiByteToWideChar`, and then encodes them to the target code page with `WideCharToMultiByte`.

`do_unshift` flushes any buffered partial codepoint at end-of-stream. On non-Windows platforms, the facet effectively becomes a no-op and returns `noconv`.

## Dependencies
- `cm_codecvt_Encoding.hxx` for encoding modes.
- Windows character-conversion APIs under `_WIN32`.
- `cm_utf8.h` for UTF-8 leading-byte classification.

## Integration Points
This facet can be imbued into standard streams used by CMake when output must respect Windows console or ANSI encodings while the internal representation remains UTF-8.

## Risks
The implementation overlays custom state onto `mbstate_t`, which is legal only because it assumes trivial storage semantics. Partial-codepoint handling is subtle and easy to regress. The facet does not implement conversion for non-Windows ANSI-like targets, so behavior differs significantly by platform.

## Test/Build Signals
Tests should cover ASCII passthrough, multibyte UTF-8 transcoding, partial codepoints split across calls, insufficient output buffer handling, invalid UTF-8, and end-of-stream flushing. Build coverage depends on Windows APIs and the continued availability of `std::codecvt`.
