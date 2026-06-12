# Research: sources/ccache/unittest/test_util_zstd.cpp

## Purpose
This file validates zstd compression/decompression helpers over `util::Bytes` buffers.

## Important APIs/data structures
- `util::zstd_compress(input, output, level)`.
- `util::zstd_decompress(input, output, expected_size)`.
- `util::Bytes` fixtures, including a hard-coded compressed representation of `"ab"`.

## Control flow
The suite first checks that compressing `ab` appends the expected zstd frame bytes to an existing output prefix. It then verifies decompression into an existing prefixed output buffer. The final roundtrip test builds a highly compressible large input, checks that compressed output is small, and confirms exact decompression back to the original bytes.

## Dependencies
The tests use `ccache/util/zstd.hpp`, `ccache/util/bytes.hpp`, doctest, and `testutil.hpp`.

## Integration points
These helpers back compressed cache entry storage, so both append semantics and exact roundtripping matter to higher-level storage code.

## Risks
The suite assumes stable zstd framing for the small golden fixture and exact append behavior into non-empty output buffers. If the wrapper changes output-initialization semantics, these tests will detect it.

## Test/build signals
The zstd suite is a practical regression signal for both deterministic small-buffer behavior and large-data roundtripping.
