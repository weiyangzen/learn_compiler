# Research: sources/ccache/src/ccache/util/zstd.cpp
## Purpose
`zstd.cpp` implements thin, expected-returning wrappers over libzstd for compression, decompression, buffer-size estimation, and supported-level selection.

## Important APIs/Data Structures
The file exports `zstd_compress`, `zstd_decompress`, `zstd_compress_bound`, and `zstd_supported_compression_level`. It operates directly on `Bytes` buffers and libzstd return codes.

## Control Flow
`zstd_compress` records the current output size, reserves enough trailing space using `ZSTD_compressBound`, compresses into that suffix, then shrinks the vector to actual compressed size. `zstd_decompress` appends `original_size` bytes of capacity, decompresses into that suffix, and resizes to the number of bytes actually produced. `zstd_supported_compression_level` clamps the requested level to `ZSTD_maxCLevel()` and returns a reason string when clamping occurs.

## Dependencies
It depends on `zstd.hpp` and `<zstd.h>`.

## Integration Points
This module is the util-level seam between ccache code and libzstd. Higher layers can treat compression failures as `tl::expected` errors instead of raw library codes.

## Risks
Decompression trusts the caller-supplied `original_size` for buffer sizing, so metadata mismatches can surface as library errors or wasted allocation. The append-oriented buffer contract also requires caller awareness.

## Test/Build Signals
Link and runtime coverage should include corrupted compressed input, zero-length decompression requests, and maximum-level clamping behavior.
