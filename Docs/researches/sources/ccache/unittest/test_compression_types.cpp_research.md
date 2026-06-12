# Research: sources/ccache/unittest/test_compression_types.cpp

## Purpose
This file exercises compression-related type conversion helpers in `ccache/core/types.hpp` and their interaction with default `Config` values.

## Important APIs/data structures
- `core::compression_level_from_config(Config)`.
- `core::compression_type_from_config(Config)`.
- `core::compression_type_from_int(int)`.
- `core::to_string(core::CompressionType)`.
- `core::CompressionType` enum values `none` and `zstd`.

## Control flow
Each test case checks one conversion path. The suite confirms default config-derived values, integer-to-enum mapping including the exceptional path for unknown integers, and enum-to-string conversion.

## Dependencies
The tests include `ccache/config.hpp`, `ccache/core/types.hpp`, and doctest.

## Integration points
These helpers bridge user configuration and storage-layer compression behavior. The tests effectively lock down the default choice of `zstd` and the integer wire format used for persisted or protocol-level compression identifiers.

## Risks
The coverage is intentionally narrow. If new compression types are introduced, this suite will fail until the mapping and stringification expectations are updated. It does not cover non-default compression levels beyond the default config path.

## Test/build signals
The `compression` suite provides a fast regression signal for enum conversion logic and default compression settings.
