# Research: sources/gcc/libbacktrace/xztest.c

## Purpose
Validates libbacktrace's built-in LZMA/XZ decompressor against fixed vectors and optionally benchmarks it against `liblzma`.

## Important APIs and Data Structures
- `struct lzma_test` stores compressed fixtures.
- `test_samples` checks embedded streams with `backtrace_uncompress_lzma`.
- `test_large` round-trips a larger external text using `lzma_easy_encoder` and compares decoding cost against `lzma_auto_decoder`.
- `average_time` computes trimmed means for timing runs.

## Control Flow
The test first runs small deterministic vectors. If `HAVE_LIBLZMA` and a source text fixture are available, it then compresses the text with the system library, verifies libbacktrace decompression byte-for-byte, and records average nanosecond timings for both implementations. Missing fixtures or libraries downgrade the large path to `UNSUPPORTED`.

## Dependencies
Depends on libbacktrace's `backtrace_uncompress_lzma`, optional `liblzma`, time measurement support, and shared test utilities.

## Integration Points
This protects any libbacktrace path that consumes XZ/LZMA-compressed debug data, following the same pattern as the zlib and zstd tests.

## Risks
The benchmark allocates multiple large buffers and constructs encoder/decoder streams manually, so resource leaks or stream-state mistakes would skew results. Coverage of malformed streams is limited because the embedded tests are success-path vectors.

## Test/Build Signals
Emits PASS/FAIL for each sample and for the large-text path, plus backtrace-versus-liblzma timing ratios when supported. Compile-time `HAVE_LIBLZMA` determines whether the comparative benchmark exists.
