# Research: sources/ccache/src/ccache/util/zstd.hpp
## Purpose
This header declares small wrappers around libzstd compression/decompression and level negotiation.

## Important APIs/Data Structures
The exported APIs are `zstd_compress`, `zstd_decompress`, `zstd_compress_bound`, and `zstd_supported_compression_level`. They use `Bytes`, `std::span`, and `tl::expected`.

## Control Flow
The interface is append-oriented because both compress and decompress write into an existing `Bytes` output buffer rather than replacing it. Compression level negotiation returns both the supported level and a reason string.

## Dependencies
It depends on `bytes.hpp`, `tl::expected`, span, tuple, and integer headers.

## Integration Points
Any cache storage path using zstd compression can use this module as a thin util wrapper instead of calling the C library directly.

## Risks
The append-to-output contract means callers must understand existing buffer contents are preserved. Decompression also assumes the caller knows the original size.

## Test/Build Signals
Linkage against libzstd is required. Runtime tests should cover append semantics, empty-input/zero-size cases, and level clamping.
