# Research: sources/gcc/libbacktrace/zstdtest.c

## Purpose
Tests libbacktrace's zstd decompressor, including concatenated compressed shards that mimic linker-produced debug payload layouts.

## Important APIs and Data Structures
- `struct zstd_test` defines embedded sample cases.
- `test_samples` allocates an output buffer and validates `backtrace_uncompress_zstd` on hand-coded inputs.
- `test_large` compresses an external text fixture in 100 KiB chunks, concatenates the frames, and compares libbacktrace's output and performance with `ZSTD_decompress`.
- `average_time` trims outlier timings.

## Control Flow
Small vectors run first and fail on any byte mismatch. The large test is optional and reads the same fixture pattern used by the zlib and LZMA tests. It deliberately compresses in chunks to approximate how `lld` shards inputs, then verifies that libbacktrace can decompress the aggregate stream into the original text before benchmarking repeated decode calls.

## Dependencies
Depends on `backtrace_uncompress_zstd`, optional system `zstd`, timing APIs, and the shared libbacktrace test harness.

## Integration Points
This is the direct regression target for zstd-compressed debug-data support, which is increasingly relevant to modern toolchains and linkers.

## Risks
Chunked recompression means the benchmark covers a more complex framing scenario than the sample vectors, but still mostly tests valid streams. As with the other decompressor tests, environmental timing noise is expected and not treated as a failure criterion.

## Test/Build Signals
Produces PASS/FAIL output for samples and the large case, plus timing ratios when `HAVE_ZSTD` and timing support are available. The chunked large test is a strong signal that concatenated zstd frames are handled correctly.
