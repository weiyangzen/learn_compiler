# Research: sources/cmake/Utilities/cmliblzma/liblzma/lz/lz_encoder.c

## Purpose
Implements the shared LZ input-window and match-finder shell used by LZ-based encoders. It owns the sliding input buffer, coordinates optional pre-filters, and delegates symbol coding to a specific LZ-family encoder such as LZMA2.

## Important APIs/Data Structures
- `lzma_coder`: owns the LZ-specific encoder vtable (`lzma_lz_encoder`), match-finder state (`lzma_mf`), and optional downstream filter coder.
- `lzma_lz_encoder_init()`: exported initializer for the shared shell.
- `lzma_lz_encoder_memusage()`: exported memory estimator.
- `lzma_mf_is_supported()`: reports whether a match finder is compiled in.
- Internal helpers `move_window()`, `fill_window()`, `lz_encoder_prepare()`, `lz_encoder_init()`, and `lz_encoder_set_out_limit()`.

## Control Flow
`lz_encode()` loops while output space remains and either input or a non-`RUN` action exists. It refills the sliding input window through `fill_window()`, then calls the LZ-specific encoder vtable to consume match-finder state and emit compressed bytes. Initialization first asks the LZ-specific backend for `lzma_lz_options`, then computes buffer and hash-table sizing, allocates/zeros those buffers, configures the selected match finder, and initializes any chained next filter.

## Dependencies
Depends on `lz_encoder.h`, `lz_encoder_hash.h`, optional `lz_encoder_hash_table.h` on big-endian builds, and `memcmplen.h`. It also relies on CRC32 initialization in small builds, shared filter-chain update helpers, and the match-finder implementations in `lz_encoder_mf.c`.

## Integration Points
This is the common encoder shell behind filter-specific encoders like LZMA2. It also supports chaining another filter underneath the LZ encoder, forwards `options_update` and optional output-limit control into the LZ-specific backend, and exposes match-finder support queries as a public API.

## Risks
Window sizing, normalization limits, and the distinction between `read_pos`, `read_limit`, `read_ahead`, and `pending` are subtle and tightly coupled to the match-finder code. Preset-dictionary handling and flush restart logic can regress easily because they intentionally rewind or skip parts of the match-finder state.

## Test/Build Signals
Feature macros control which match finders exist, so coverage should include multiple compiled configurations. Good behavioral signals include preset-dictionary compression, sync-flush restart paths, huge-dictionary boundary checks, and big-endian hash-table builds.
