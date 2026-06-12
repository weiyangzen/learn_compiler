# Research: sources/ccache/src/ccache/core/cacheentry.hpp

## Purpose
`cacheentry.hpp` declares the binary container format and API used for ccache manifest/result cache entries. It exposes both the header metadata representation and the owning `CacheEntry` wrapper that can parse, validate, and serialize entries.

## Important APIs/data structures
- Format documentation block describing header, payload, epilogue, integer endianness, entry types, compression types, and checksum fields.
- `const uint16_t k_ccache_magic = 0xccac;`
- `class CacheEntry`
  - `static const uint8_t k_format_version;`
  - `constexpr static uint8_t default_compression_level = 1;`
  - nested `class Header`
  - parsing/validation accessors
  - serialization overloads from `Serializer&` or raw payload span
- `Header` fields expose entry metadata directly.

## Control flow
- The header defines the public contract of entry parsing and serialization:
  - construct `Header` from config or raw bytes;
  - construct `CacheEntry` from bytes;
  - call `verify_checksum` and `payload`;
  - serialize new entries from header plus payload serializer.
- The format comment serves as the key invariant source for implementers and reviewers.

## Dependencies
- Includes serializer and type declarations plus `util::Bytes`.
- Uses standard filesystem, function, span, string, and integer types.
- Forward-declares `Config`.

## Integration points
- Consumers in storage/result/manifest code rely on this declaration to treat cache entries generically.
- `filerecompressor` and inspection/debug tooling can use `Header` directly without involving higher-level result semantics.

## Risks
- Because fields are public, callers can mutate header state freely before serialization; correctness relies on disciplined use.
- The format specification in comments must remain synchronized with `cacheentry.cpp`.

## Test/build signals
- The structured format comment suggests this header is the right anchor for golden-format and interoperability tests.
- Any change here has broad binary-compatibility implications and should be treated as a cache-format migration.
