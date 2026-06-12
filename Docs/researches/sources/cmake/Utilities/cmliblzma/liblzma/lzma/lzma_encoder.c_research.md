# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma_encoder.c

## Purpose
Implements the main LZMA1 encoder engine: symbol emission, match/literal probability updates, stream finalization, option validation, state resets, property encoding, and integration with the surrounding LZ match-finder layer.

## Important APIs/data structures
- Core exported functions:
  - `lzma_lzma_encode()`
  - `lzma_lzma_encoder_reset()`
  - `lzma_lzma_encoder_create()`
  - `lzma_lzma_encoder_init()`
  - `lzma_lzma_encoder_memusage()`
  - `lzma_lzma_lclppb_encode()`
  - `lzma_lzma_props_encode()`
  - `lzma_mode_is_supported()`
- Internal helpers:
  - literal encoders `literal_matched()` and `literal()`
  - length coding via `length_update_prices()` and `length()`
  - match emitters `match()`, `rep_match()`, `encode_symbol()`
  - startup/finalization helpers `encode_init()` and `encode_eopm()`
  - option handling helpers `is_options_valid()`, `set_lz_options()`, `length_encoder_reset()`
- State lives in `lzma_lzma1_encoder` from `lzma_encoder_private.h`.

## Control flow
`lzma_lzma_encode()` is the hot path. It lazily emits the mandatory first literal via `encode_init()`, flushes any pending range-encoder bytes, then repeatedly asks either `lzma_lzma_optimum_fast()` or `lzma_lzma_optimum_normal()` for the next `(back,len)` decision. Each chosen symbol is converted into literal/match/repeated-match range-coder symbols by `encode_symbol()`, pessimistically checked with `rc_encode_dummy()` when output-size limiting is active, committed to `uncomp_size`, and then physically encoded through `rc_encode()`.

When the match finder is drained or chunk/output limits are hit, the function exports `uncomp_size`, optionally emits an end-of-payload marker for plain LZMA1, flushes the range coder, and either returns `LZMA_STREAM_END` or leaves `is_flushed` set so a later call can finish draining buffered bytes.

Initialization paths validate options early, derive `lzma_lz_options`, allocate the encoder if needed, choose fast vs. normal mode, configure end-marker policy for `LZMA1`, `LZMA1EXT`, or `LZMA2`, and then reset all probability models and price-table counters in `lzma_lzma_encoder_reset()`. Property helpers pack or validate the standard single-byte `lc/lp/pb` encoding plus dictionary size.

## Dependencies
- Includes `lzma2_encoder.h`, `lzma_encoder_private.h`, and `fastpos.h`.
- Uses range-encoder primitives from `range_encoder.h`.
- Delegates LZ parsing and buffering to the match-finder/LZ layer (`lzma_lz_encoder_*`, `mf_find`, `mf_skip`, `mf_position`, `mf_avail`).
- Calls optimal-parser implementations in `lzma_encoder_optimum_fast.c` and `lzma_encoder_optimum_normal.c`.

## Integration points
- `lzma_lzma_encoder_init()` is the filter-facing entry used by raw encoder initialization.
- `lzma_encoder_init()` plugs function pointers (`code`, `set_out_limit`) into the generic `lzma_lz_encoder`.
- `lzma_lzma_encoder_create()` is reused by LZMA2 to create/reset the raw LZMA backend without building a standalone LZMA1 stream.
- `lzma_lzma_set_out_limit()` supports size-limited output generation, which disables EOPM and reports how much input fit.

## Risks
- Correctness depends on tight coordination among match-finder state, deferred range-coder symbols, and dummy size simulation. A mismatch can corrupt output or break bounded-output mode.
- Literal/match state transitions are encoded through macros and duplicated price-model logic; subtle regressions are easy in maintenance.
- `lzma_lzma_encoder_create()` computes `dist_table_size` by rounding dictionary size up to the next power of two and rejects sizes above 1.5 GiB; changing upstream LZ constraints requires keeping this logic in sync.
- LZMA1/LZMA1EXT/LZMA2 semantics diverge around EOPM and flushing, so mode-specific regressions are possible if code paths are unified carelessly.

## Test/build signals
- Build signal: `lzma_lzma_props_encode()` is compiled only under `HAVE_ENCODER_LZMA1`; internal creation/reset APIs are additionally exposed when `LZMA_LZ_ENCODER_H` is present in the header.
- Runtime signals: returns `LZMA_OK`, `LZMA_STREAM_END`, `LZMA_OPTIONS_ERROR`, `LZMA_BUF_ERROR`, `LZMA_MEM_ERROR`, or `LZMA_PROG_ERROR`.
- Assertions document critical assumptions around initialization, match lengths, pending flush state, and LZMA2 chunking limits.
