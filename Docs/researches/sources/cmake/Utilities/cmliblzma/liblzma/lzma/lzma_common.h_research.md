# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma_common.h

## Purpose
Defines private shared constants, enums, macros, and inline helpers common to LZMA encoders and decoders, especially state modeling, literal coding layout, match-length coding, and match-distance coding.

## Important APIs/Data Structures
- `is_lclppb_valid()`: inline validator for `lc/lp/pb` option triples.
- `lzma_lzma_state` enum and state-transition macros such as `update_literal`, `update_match`, `update_long_rep`, `update_short_rep`, and `is_literal_state`.
- Literal-coder constants and helpers like `LITERAL_CODER_SIZE`, `LITERAL_CODERS_MAX`, `literal_mask_calc`, `literal_subcoder`, and `literal_init()`.
- Match-length and match-distance constants such as `MATCH_LEN_MIN`, `MATCH_LEN_MAX`, `DIST_STATES`, `DIST_SLOT_BITS`, `FULL_DISTANCES`, `ALIGN_BITS`, and `REPS`.

## Control Flow
Most executable logic is inline or macro-based. State-transition macros encode the LZMA probability-model state machine, while `literal_init()` resets the probability tree for every literal coder derived from `lc` and `lp`.

## Dependencies
Includes `common.h` and `range_common.h` for base types, probability primitives, and bit-reset helpers.

## Integration Points
Included by both LZMA encoder and decoder implementations. It is the shared semantic core that keeps probability model layout and state transitions consistent across both directions.

## Risks
This header is format-semantic infrastructure: any change here can silently desynchronize encoder and decoder behavior. The macro-heavy design also makes misuse easy if callers do not respect the assumptions about valid state values and option ranges.

## Test/Build Signals
End-to-end LZMA encode/decode round trips are the real signal. Unit-level coverage should include `lc/lp/pb` validation, state-transition expectations, and literal-probability initialization sizing.
