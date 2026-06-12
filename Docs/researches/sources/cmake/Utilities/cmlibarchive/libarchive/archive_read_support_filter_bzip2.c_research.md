# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_filter_bzip2.c

## Purpose
This file adds bzip2 read-filter support to libarchive. It can either register a native bzlib-backed decompressor or, when the library is unavailable, detect bzip2 input and fall back to launching an external `bzip2 -d` program.

## Important APIs/data structures
- `bzip2_reader_bid()` verifies the `BZh[1-9]` signature plus block/end markers and returns the number of confirmed bits.
- `archive_read_support_filter_bzip2()` registers the bidder and reports `ARCHIVE_OK` for native support or `ARCHIVE_WARN` when only external-program fallback is available.
- With bzlib present, `struct private_data` holds the `bz_stream`, output block, initialization state, and EOF state.
- `bzip2_reader_init()` either calls `__archive_read_program(self, "bzip2 -d")` or allocates native decompression state and assigns the filter vtable.
- `bzip2_filter_read()` lazily initializes the bzlib decoder, pulls compressed bytes from the upstream filter with `__archive_read_filter_ahead()`, decompresses into a 64 KiB output block, and consumes upstream bytes through `__archive_read_filter_consume()`.
- `bzip2_filter_close()` finalizes the bzlib stream and frees allocations.

## Control flow
1. Registration installs a bidder named `bzip2`.
2. During bidding, the filter checks the fixed header and block-marker structure before the pipeline chooses it.
3. Native initialization allocates output storage but delays `BZ2_bzDecompressInit()` until the first read.
4. `bzip2_filter_read()` loops until it fills the output block, reaches end-of-stream, or encounters an error.
5. On `BZ_STREAM_END`, it finalizes the bzlib stream, marks the decoder invalid, and allows subsequent concatenated streams to be reinitialized on later reads.
6. Close finalizes any still-active bzlib state and releases memory.

## Dependencies
- Optional native dependency on bzlib through `<cm3p/bzlib.h>` with `HAVE_BZLIB_H` and `BZ_CONFIG_ERROR`.
- Fallback dependency on the generic external-program filter in `archive_read_support_filter_program.c`.
- Core reader helpers from `archive_read_private.h`.

## Integration points
- Registers through `__archive_read_register_bidder()` and fits the shared filter bidder/vtable model.
- Uses `__archive_read_program()` as the common escape hatch when native decompression is unavailable.
- Error paths report through the embedded `archive` object so outer callers get context-specific diagnostics.

## Risks
- Header verification is stronger than many other filters but still does not fully validate the stream before selection.
- Native decompression treats missing upstream data as truncated input and fails hard, so damaged archives surface as fatal read errors.
- The fallback path depends on an external `bzip2` executable being available in the runtime environment.
- Resource correctness depends on matching `BZ2_bzDecompressInit()`/`End()` transitions; partial initialization bugs would leak or double-finalize.

## Test/build signals
- Build mode changes substantially with and without bzlib.
- Good regression signals include native decode, external-program fallback, concatenated stream handling, and truncated-input diagnostics.
- The deprecated `archive_read_support_compression_bzip2()` alias remains active before libarchive 4.0.
