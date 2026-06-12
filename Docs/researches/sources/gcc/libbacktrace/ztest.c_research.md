# Research: sources/gcc/libbacktrace/ztest.c

## Purpose
Tests libbacktrace's internal zlib-compatible decompressor used for `ZLIB`-prefixed debug payloads such as `.gnu_debugdata`.

## Important APIs and Data Structures
- `struct zlib_test` defines embedded compressed/uncompressed sample pairs.
- `test_samples` validates a set of hand-coded compressed payloads.
- `test_large` compresses a large text with system zlib and checks both correctness and performance against libbacktrace's decoder.
- `average_time` smooths benchmark measurements when zlib support is available.

## Control Flow
`main` creates a backtrace state, runs sample tests, then attempts a larger benchmark using a known text fixture under `SRCDIR`. Sample tests synthesize the `ZLIB` container header expected by `backtrace_uncompress_zdebug`, then verify length and byte-for-byte output. The large test is optional: if the text fixture or zlib timing support is missing, it prints `UNSUPPORTED` instead of failing.

## Dependencies
Depends on libbacktrace internal decompression entry point `backtrace_uncompress_zdebug`, optional system zlib APIs, timing APIs, file I/O, and the shared test harness.

## Integration Points
This is the direct regression test for compressed debug-data support consumed indirectly by minidebuginfo scenarios like `mtest.c`.

## Risks
Benchmark numbers are environment-sensitive and are not pass/fail criteria beyond correctness. The large test allocates and frees sizeable buffers and assumes the external fixture exists in one of two source-tree locations.

## Test/Build Signals
Prints PASS/FAIL per sample and for the large case, plus comparative timing numbers when benchmarking is possible. `HAVE_ZLIB` and `HAVE_CLOCK_GETTIME` materially affect coverage depth.
