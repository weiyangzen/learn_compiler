# Research: sources/ccache/src/ccache/core/cacheentrydatareader.hpp

## Purpose
`cacheentrydatareader.hpp` provides a small inline reader for decoding big-endian fields and slices from a cache-entry byte span. It is the low-level parser primitive used by `CacheEntry` and related binary formats.

## Important APIs/data structures
- `class CacheEntryDataReader`
  - constructor from `std::span<const uint8_t>`
  - `read_bytes`
  - `read_and_copy_bytes`
  - `read_str`
  - templated `read_int<T>()`
  - templated `read_int(T& value)`
- Internal state: `std::span<const uint8_t> m_data`, advanced as bytes are consumed.

## Control flow
- Each read operation validates that enough bytes remain.
- On underflow, it throws `core::Error` with a byte-deficit message.
- Successful reads return spans/views or copy/convert bytes, then advance `m_data` by the consumed length.
- Integer reads convert from big-endian via `util::big_endian_to_int`.

## Dependencies
- Includes `core/exceptions.hpp`, conversion and formatting helpers, and string utilities.
- Uses `span`, `string_view`, and `cstddef`.

## Integration points
- `core/cacheentry.cpp` is the immediate consumer for parsing cache-entry headers and fixed-width fields.
- Any future binary metadata format in ccache can reuse this reader to stay consistent with cache-entry encoding.

## Risks
- `read_str` returns `string_view` into the underlying source buffer, so caller lifetime management matters.
- The reader is intentionally minimal; it does not track field semantics, only byte boundaries, so callers must apply higher-level validation.

## Test/build signals
- This header is ideal for unit tests around underflow behavior and endian conversion.
- Since methods are inline, compiler diagnostics and optimization behavior will surface directly in consuming translation units.
