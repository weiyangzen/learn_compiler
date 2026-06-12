# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_util.c

## Purpose
Provides utility functions for validating and computing `.xz` Block sizes from `lzma_block` metadata.

## Important APIs/Data Structures
- `lzma_block_compressed_size(...)` derives `compressed_size` from an unpadded total size.
- `lzma_block_unpadded_size(const lzma_block *block)` validates and computes the unpadded Block size.
- `lzma_block_total_size(const lzma_block *block)` rounds the unpadded size up to the four-byte padded total.

## Control Flow
Each helper first validates the subset of `lzma_block` fields relevant to the requested computation, then either derives a size or returns `0`/`LZMA_DATA_ERROR` for invalid combinations. `lzma_block_total_size` is a thin wrapper over `lzma_block_unpadded_size`.

## Dependencies
Depends on `common.h` and `index.h` for Block-related constants and VLI helpers.

## Integration Points
Used by Block header parsing/encoding and by index/accounting code that needs authoritative Block size calculations.

## Risks
These functions double as validators, so downstream code often treats `0` and `LZMA_VLI_UNKNOWN` semantically. Misinterpreting those sentinel results would create subtle size-accounting bugs.

## Test/Build Signals
The logic is format-driven rather than platform-driven; build signals are mainly the shared constants `UNPADDED_SIZE_MIN`, `UNPADDED_SIZE_MAX`, and check-size helpers.
