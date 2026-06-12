# Research: sources/cmake/Utilities/cmzlib/deflate.c

## Purpose
`deflate.c` implements the core DEFLATE encoder used by cmzlib. It owns stream initialization, wrapper/header and trailer emission, dictionary handling, pending-output management, and the actual compression strategies for stored, fast, slow, run-length, and Huffman-only modes.

## Important APIs/data structures
- Public entry points: `deflateInit_()`, `deflateInit2_()`, `deflate()`, `deflateEnd()`, `deflateReset()`, `deflateResetKeep()`, `deflateSetDictionary()`, `deflateGetDictionary()`, `deflateSetHeader()`, `deflatePending()`, `deflatePrime()`, `deflateParams()`, `deflateTune()`, `deflateBound()`, `deflateCopy()`.
- Internal state validation: `deflateStateCheck()`.
- Buffering helpers: `read_buf()`, `fill_window()`, `flush_pending()`, `putShortMSB()`.
- Match/compression helpers: `longest_match()`, `deflate_stored()`, `deflate_fast()`, `deflate_slow()`, `deflate_rle()`, `deflate_huff()`.
- Core state object: `deflate_state` from `deflate.h`, especially `window`, `prev`, `head`, `lookahead`, `strstart`, `pending_buf`, `gzhead`, and Huffman bookkeeping fields.
- Strategy dispatch is driven by `configuration_table[]`, which maps compression level to search heuristics and the concrete block compressor.

## Control flow
- Initialization starts in `deflateInit2_()`, which validates zlib ABI compatibility, resolves wrapper mode from `windowBits`, allocates the `deflate_state` and major work buffers, configures hash/window sizes, and ends with `deflateReset()`.
- `deflateResetKeep()` resets counters, wrapper state, checksums, and tree state without rebuilding the full LZ77 dictionary allocation; `deflateReset()` additionally reinitializes the match finder via `lm_init()`.
- `deflate()` is the main state machine:
  - Validates stream state and flush semantics.
  - Flushes any pending bytes first.
  - Emits zlib or gzip headers depending on `s->status` and `s->wrap`, including optional gzip extra/name/comment/HCRC sub-states.
  - Dispatches to one block compressor based on level and strategy.
  - Performs flush-specific block finalization for `Z_PARTIAL_FLUSH`, `Z_BLOCK`, `Z_SYNC_FLUSH`, and `Z_FULL_FLUSH`.
  - Emits trailer bytes on `Z_FINISH` and prevents duplicate trailer writes by negating `s->wrap`.
- `fill_window()` maintains the sliding dictionary: it refills input into the upper half of the window, slides existing history down when required, updates hash chains, and zeroes guard bytes past valid input to keep match scanning deterministic under memory checkers.
- `deflate_stored()` bypasses compression where beneficial, sometimes copying directly from `next_in` to `next_out` while still preserving enough history to support later strategy changes.
- `deflate_fast()` and `deflate_slow()` perform LZ77 matching with different tradeoffs. `fast` emits matches greedily, while `slow` uses lazy evaluation by comparing the current match against a possible better match one byte later.
- `deflate_rle()` only emits distance-1 runs, and `deflate_huff()` emits literals only.

## Dependencies
- Includes `deflate.h` for `deflate_state`, constants, tree macros, and internal tree function declarations.
- Uses checksum helpers from the broader zlib utility layer through `zutil.h` transitively: `adler32()`, `crc32()`, `zmemcpy()`, `zmemzero()`, allocation macros, and error codes.
- Relies on Huffman/tree routines declared in `deflate.h` and implemented elsewhere: `_tr_init()`, `_tr_tally()`, `_tr_flush_block()`, `_tr_flush_bits()`, `_tr_align()`, `_tr_stored_block()`.
- Uses gzip metadata type `gz_headerp` from public zlib headers when gzip wrapping is enabled.

## Integration points
- Upstream callers are the public zlib compression APIs and the gzip writer path in `gzwrite.c`, which initializes a gzip-configured deflater with `deflateInit2(..., MAX_WBITS + 16, ...)`.
- The pending output protocol (`pending_buf`, `flush_pending()`) is the bridge between the encoder’s internal bit/byte emission and the caller-provided `z_stream` output buffer.
- Dictionary APIs must align with the inflate-side dictionary verification logic in `inflate.c`; zlib-wrapped dictionaries update Adler-32 so the decoder can demand the same dictionary by checksum.
- Gzip header emission integrates with `gz_header` structures that may be supplied by consumers through `deflateSetHeader()`.
- `deflateParams()` is consumed by `gzsetparams()` in `gzwrite.c` to retune compression on an open gzip output stream.

## Risks
- Header/trailer handling is stateful and wrapper-dependent; misuse of `wrap`, repeated `Z_FINISH`, or premature input after finish returns buffer or stream errors instead of silently recovering.
- `deflateParams()` can force block flushing and hash-state repair when changing levels; callers that expect immediate parameter switches without buffer drainage can hit `Z_BUF_ERROR`.
- The matching code intentionally reads ahead into initialized guard bytes for speed. The file explicitly zeroes high-water regions to avoid tool warnings; regressions there could surface as nondeterministic sanitizer noise.
- Gzip optional header emission spans multiple states and can return mid-header when output space is small. Any caller assuming one-call header completion would be wrong.
- Stored-mode direct-copy logic keeps enough history for later strategy changes; modifying that path incorrectly can break `deflateParams()` transitions from level 0 to compressed levels.

## Test/build signals
- Compile-time feature flags materially change behavior: `FASTEST`, `GZIP`, `NO_GZIP`, `LIT_MEM`, `UNALIGNED_OK`, `ZLIB_DEBUG`, `MAXSEG_64K`.
- `deflateBound()` documents expected expansion bounds and is a good sanity target for buffer-sizing tests across wrapper modes and parameter combinations.
- Reset/copy APIs and wrapper transitions are critical regression points because `gzwrite.c` depends on `Z_FINISH` followed by `deflateReset()` semantics to start subsequent gzip members.
- The file contains extensive assertions and debug traces under `ZLIB_DEBUG`, which are useful build-time signals for state invariants and match correctness.
