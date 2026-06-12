# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma_encoder_optimum_normal.c

## Purpose
Implements the normal-mode optimal parser for LZMA encoding. It computes price-based dynamic-programming decisions across literals, repeated matches, normal matches, and compound patterns like literal+rep or match+literal+rep.

## Important APIs/data structures
- Exported function: `lzma_lzma_optimum_normal(lzma_lzma1_encoder*, lzma_mf*, uint32_t* back_res, uint32_t* len_res, uint32_t position)`.
- Key helpers:
  - price calculators `get_literal_price()`, `get_len_price()`, `get_short_rep_price()`, `get_pure_rep_price()`, `get_rep_price()`, `get_dist_len_price()`
  - table refreshers `fill_dist_prices()` and `fill_align_prices()`
  - optimal-path helpers `make_literal()`, `make_short_rep()`, `backward()`, `helper1()`, `helper2()`
- Uses `lzma_optimal opts[OPTS]` and price tables embedded in `lzma_lzma1_encoder`.

## Control flow
Before doing heavy work, the function first serves pending decisions if `opts_end_index != opts_current_index`. Otherwise it refreshes distance and alignment price tables when the counters cross thresholds and `mf->read_ahead == 0`. `helper1()` seeds the DP frontier from the current position: it collects current matches and rep lengths, prices the literal and short-rep options, populates base prices for repeated matches and normal matches, and may return immediately for obvious long-match cases.

If more exploration is required, `helper2()` advances each candidate position. It reconstructs the encoder state and rep history that would exist at that point, prices the next literal, repeated matches, normal matches, and special compound sequences, and extends `len_end` as new farther-reaching candidates appear. Once the frontier is built or a `nice_len` match terminates exploration, `backward()` rewrites the predecessor chain into forward order and returns the first decision.

## Dependencies
- Includes `lzma_encoder_private.h`, `fastpos.h`, and `memcmplen.h`.
- Uses price helpers from `rangecoder/price.h` and encoder-maintained probability arrays.
- Depends on match-finder APIs and `lzma_memcmplen()` for expanding match lengths.

## Integration points
- Called from `lzma_lzma_encode()` when the encoder is in `LZMA_MODE_NORMAL`.
- Consumes and updates encoder-wide price tables (`dist_slot_prices`, `dist_prices`, `align_prices`) and parser bookkeeping fields (`opts_end_index`, `opts_current_index`, cached matches).

## Risks
- This is the densest encoder decision logic in the subset; maintainability risk is high because price propagation, state reconstruction, and predecessor rewriting are tightly coupled.
- Incorrect state replay in `helper2()` would poison later price comparisons and could silently degrade compression or emit invalid symbol sequences.
- Price table refresh thresholds (`1 << 7`, `ALIGN_SIZE`) are implicit tuning constants; changing surrounding probability update cadence requires revisiting them.
- The function intentionally mixes compression-ratio logic and code-size/speed micro-optimizations, so local cleanups can have non-local performance effects.

## Test/build signals
- Build signal: only meaningful in encoder-enabled builds with normal mode support.
- Runtime signal: no explicit error return; outcomes surface as parser decisions, compression ratio, and adherence to assertions like `cur < OPTS`.
- Comments note historical divergence from LZMA SDK, especially around when price tables are updated, which is useful when comparing outputs against upstream behavior.
