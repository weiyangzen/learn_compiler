# Research: sources/ccache/src/ccache/core/types.cpp
## Purpose
Implements stringification and config-to-enum translation for cache entry types and compression settings.

## Important APIs/Data Structures
- `to_string(CacheEntryType)`
- `compression_level_from_config`
- `compression_type_from_config`
- `compression_type_from_int`
- `to_string(CompressionType)`

## Control Flow
- Functions are simple switches and config probes: if compression is disabled, the level/type resolve to `0` and `CompressionType::none`; otherwise they use zstd.
- Unknown integer compression types throw `core::Error`.

## Dependencies
- Depends on `Config`, `core::Error`, assertions, and formatting helpers.

## Integration Points
- Called wherever cache-entry headers or storage backends need to encode/decode compression metadata.

## Risks
- Enum expansion requires synchronized switch updates; `compression_type_from_int` is intentionally strict and will break on unrecognized persisted values.

## Test/Build Signals
- Small deterministic mapping layer; coverage should focus on unknown-type failures and config-driven compression toggles.
