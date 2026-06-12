# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma_encoder_private.h

## Purpose
Defines the private encoder-side data layout and helper declarations shared by the LZMA encoder implementation and both optimum-parsing modules.

## Important APIs/data structures
- Utility macro `not_equal_16(a, b)` for fast two-byte mismatch tests, with unaligned-access optimization.
- `OPTS`: size of the dynamic-programming window.
- `lzma_length_encoder`: probability arrays plus cached length-price tables and per-position refresh counters.
- `lzma_optimal`: one DP node containing parser state, predecessor links, pricing, and rep history.
- `struct lzma_lzma1_encoder_s`: full encoder state including:
  - `lzma_range_encoder rc`
  - output-limiting fields
  - LZMA state and rep distances
  - match cache and parser scratch state
  - probability arrays mirroring decoder-side models
  - price tables for distances and align bits
  - `opts` DP array
- Function declarations:
  - `lzma_lzma_optimum_fast(...)`
  - `lzma_lzma_optimum_normal(...)`

## Control flow
This header does not execute logic, but its layout explains the encoder pipeline: match finder results feed either a fast heuristic parser or a normal DP parser, decisions are emitted through the range encoder, and multiple cached price tables are maintained alongside the probability models.

## Dependencies
- Includes `lz_encoder.h`, `range_encoder.h`, `lzma_common.h`, and `lzma_encoder.h`.
- Reuses common constants such as `REPS`, `STATES`, `POS_STATES_MAX`, `DIST_STATES`, `FULL_DISTANCES`, and `MATCH_LEN_MAX`.

## Integration points
- Shared by `lzma_encoder.c`, `lzma_encoder_optimum_fast.c`, and `lzma_encoder_optimum_normal.c`.
- The mirrored probability/layout comments explicitly tie this struct to decoder-side arrays, which helps keep model semantics aligned across encode and decode.

## Risks
- Any layout change affects all encoder modules and potentially performance due to cache footprint.
- The struct intentionally duplicates large probability and price arrays; accidental stack copies or by-value passing would be catastrophic.
- Comments note that some fields must stay behaviorally aligned with decoder-side structures; drifting semantics would break bitstream compatibility.

## Test/build signals
- Build signal: internal-only header guard `LZMA_LZMA_ENCODER_PRIVATE_H`.
- Runtime-related signal: the presence of counters and cached tables indicates that parser quality and speed depend on periodic table refresh instead of recomputing everything per symbol.
