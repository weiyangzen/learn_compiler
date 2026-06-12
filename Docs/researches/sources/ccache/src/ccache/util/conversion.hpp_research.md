# Research: sources/ccache/src/ccache/util/conversion.hpp

## Purpose
Provides lightweight binary/string conversion helpers and big-endian integer serialization utilities.

## Important APIs/data structures
Key APIs are `big_endian_to_int`, `int_to_big_endian`, `to_span`, `to_string`, and `to_string_view`, with specializations for `uint8_t`, `int8_t`, `std::string`, `std::string_view`, `std::span<const uint8_t>`, `Bytes`, and `std::filesystem::path`.

## Control flow
All functionality is inline. Integer serialization/deserialization loops over byte positions, while string/span conversions reinterpret storage without copying unless a string object must be produced.

## Dependencies
Depends on `util::Bytes`, fixed-width integer types, spans, strings, and filesystem paths.

## Integration points
This header supports protocol code, generic joining/formatting helpers, and any component that needs predictable byte-order conversion or string/byte bridging.

## Risks
The generic templates assume integral-like shiftable types for endian conversion. `to_string_view` and `to_span` expose non-owning views, so lifetime mistakes are easy if callers store them.

## Test/build signals
Its inline-only, low-level nature makes it ideal for small focused tests. The presence of endian helpers indicates some protocols in the codebase care about explicit wire encoding even if the helper client currently uses host order elsewhere.
