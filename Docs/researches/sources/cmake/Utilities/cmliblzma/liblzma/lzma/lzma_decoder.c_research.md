# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma_decoder.c

## Purpose
Implements the stateful LZMA1 decoder used behind the liblzma LZ wrapper. It owns probability tables, repeated-distance history, range-decoder state, resumable decode sequencing, property decoding, and memory sizing helpers.

## Important APIs/data structures
- `lzma_lzma1_decoder`: main decoder state with literal/match probability arrays, `lzma_range_decoder rc`, repeated distances `rep0..rep3`, `uncompressed_size`, `allow_eopm`, and resumable fields like `sequence`, `probs`, `symbol`, `limit`, `offset`, and `len`.
- `lzma_length_decoder`: grouped probabilities for low/mid/high match-length decoding.
- Exported entry points:
  - `lzma_lzma_decoder_create()`
  - `lzma_lzma_decoder_init()`
  - `lzma_lzma_lclppb_decode()`
  - `lzma_lzma_decoder_memusage_nocheck()`
  - `lzma_lzma_decoder_memusage()`
  - `lzma_lzma_props_decode()`
- Internal hooks exposed through `lzma_lz_decoder`:
  - `lzma_decode()`
  - `lzma_decoder_reset()`
  - `lzma_decoder_uncompressed()`

## Control flow
`lzma_decode()` first resumes or initializes the range coder via `rc_read_init()`, snapshots hot state into locals, and then runs a dual-mode decode loop. The fast path uses non-resumable macros when there is guaranteed input and dictionary room; it decodes either a literal or a match, then dispatches into normal-match or repeated-match distance/length handling. The slow path mirrors the same logic with explicit `SEQ_*` cases so decoding can pause on input exhaustion or dictionary/output boundaries and continue exactly where it stopped.

Distance decoding uses `dist_slot`, `pos_special`, direct bits, and `pos_align` to reconstruct `rep0`, with `UINT32_MAX` reserved as the end-of-payload marker. Completed literals and matches are written through dictionary helpers such as `dict_put()`, `dict_put_safe()`, and `dict_repeat()`. On exit the function writes all local decoder state back into `lzma_lzma1_decoder`, updates remaining known uncompressed size, validates overshoot conditions, and resets the range decoder when a stream or chunk reaches `LZMA_STREAM_END`.

Initialization flows through `lzma_lzma_decoder_create()` and internal `lzma_decoder_init()`, which validate `lc/lp/pb`, select uncompressed-size / EOPM policy for `LZMA_FILTER_LZMA1EXT`, attach callbacks into the LZ layer, and then call `lzma_decoder_reset()` to reset every probability tree and decoder field.

## Dependencies
- Internal liblzma headers: `lz_decoder.h`, `lzma_common.h`, `lzma_decoder.h`, `range_decoder.h`.
- Heavily depends on dictionary/match-state macros from `lzma_common.h` and `lz_decoder.h`, including `literal_subcoder`, state-transition macros, and dictionary access helpers.
- Uses range-decoder macros from `range_decoder.h` such as `rc_if_0`, `rc_bittree*`, `rc_direct`, and safe resumable variants.

## Integration points
- Serves as the concrete decoder implementation for the higher-level `lzma_lz_decoder` framework.
- `lzma_lzma_decoder_init()` is the filter-facing entry for raw decoder chain construction.
- `lzma_lzma_props_decode()` and `lzma_lzma_lclppb_decode()` translate raw filter properties into `lzma_options_lzma`.
- `lzma_decoder_uncompressed()` lets LZMA2 or extended LZMA1 callers set expected output length and EOPM acceptance.

## Risks
- The decode loop relies on large macro expansions and duplicated fast/slow logic; behavior drift between those paths would be hard to spot.
- The `pos_special + rep0 - symbol - 1` arithmetic is explicitly noted as violating the C standard's pointer-arithmetic rules, even though surrounding assertions constrain intended use.
- Stream-finish correctness depends on subtle interaction between known uncompressed size, dummy normalization bytes, and `allow_eopm`.
- Corruption handling hinges on many state invariants (`dict_is_distance_valid`, sequence values, `uncompressed_size` underflow avoidance); regressions here would surface as silent bad output or false `LZMA_DATA_ERROR`.

## Test/build signals
- Build-time signal: this file is compiled as part of liblzma decoder support and conditionally exposes extra APIs when `LZMA_LZ_DECODER_H` is available through the header.
- Runtime signals: returns `LZMA_OK`, `LZMA_STREAM_END`, `LZMA_DATA_ERROR`, `LZMA_MEM_ERROR`, `LZMA_OPTIONS_ERROR`, or `LZMA_PROG_ERROR` depending on stage.
- Defensive assertions document expected ranges for decoded symbols, distances, match lengths, and state transitions; debug builds would catch many invariant breaks.
