# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma_encoder_optimum_fast.c

## Purpose
Implements the fast heuristic parser for LZMA encoding. It chooses between literal, repeated match, and normal match using a small number of local lookahead checks instead of full dynamic programming.

## Important APIs/data structures
- Single exported function: `lzma_lzma_optimum_fast(lzma_lzma1_encoder*, lzma_mf*, uint32_t* back_res, uint32_t* len_res)`.
- Uses encoder state fields `reps`, `matches`, `matches_count`, and `longest_match_length`.
- Helper macro `change_pair(small_dist, big_dist)` biases decisions by distance magnitude.

## Control flow
The function first fetches current match-finder results, reusing cached values when `mf->read_ahead == 1`. It immediately falls back to a literal if fewer than two bytes remain. Next it scans the four repeated distances, preferring a rep match that reaches `nice_len`, otherwise remembering the best rep candidate.

If no ideal rep exists, it considers the best normal match from `coder->matches`. It applies a small set of heuristics to downgrade suspicious short/far matches, compare rep length against normal length, and peek one byte ahead by calling `mf_find()` again. That one-byte lookahead can cause the current byte to be emitted as a literal if the next position produces a clearly better match. The chosen `(back,len)` is returned and the match finder is advanced with `mf_skip()` for the consumed bytes.

## Dependencies
- Includes `lzma_encoder_private.h` and `memcmplen.h`.
- Relies on match-finder APIs `mf_find()`, `mf_skip()`, `mf_ptr()`, and `mf_avail()`.
- Uses `lzma_memcmplen()` and `memcmp()` for byte-level extension checks.

## Integration points
- Called from `lzma_lzma_encode()` when `options->mode == LZMA_MODE_FAST`.
- Shares the encoder's cached match arrays and repeated-distance history with the main encoder state.

## Risks
- The heuristic nature means quality and performance depend on carefully tuned thresholds like `nice_len`, the `change_pair()` rule, and one-byte lookahead conditions.
- It mutates cached `longest_match_length` and `matches_count` for the next byte, so misuse outside the expected call pattern could desynchronize the parser.
- Short/far match downgrades and rep-vs-normal tie breaks are compact but non-obvious, making regressions easy during tuning.

## Test/build signals
- Build signal: compiled only into encoder-enabled liblzma builds.
- Runtime signal: no direct error return; correctness is observable through compression ratio, emitted symbol choices, and match-finder advancement assertions.
- Internal assertions document assumptions about `read_ahead`, available bytes, and skipped lengths.
