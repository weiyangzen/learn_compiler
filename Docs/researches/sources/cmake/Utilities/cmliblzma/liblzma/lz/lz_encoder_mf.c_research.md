# Research: sources/cmake/Utilities/cmliblzma/liblzma/lz/lz_encoder_mf.c

## Purpose
Implements liblzma’s match finders: hash-chain (`HC3`, `HC4`) and binary-tree (`BT2`, `BT3`, `BT4`) search/skip routines over the shared sliding-window state.

## Important APIs/Data Structures
- `lzma_mf_find()`: common wrapper that invokes the configured match finder, validates/debug-checks results, extends the longest match, and advances read-ahead.
- Specific exported match finders and skip routines: `lzma_mf_hc3_find/skip`, `lzma_mf_hc4_find/skip`, `lzma_mf_bt2_find/skip`, `lzma_mf_bt3_find/skip`, `lzma_mf_bt4_find/skip`.
- Internal helpers `normalize()`, `move_pos()`, `move_pending()`, `hc_find_func()`, `bt_find_func()`, and `bt_skip_func()`.

## Control Flow
The file maintains a moving dictionary position plus hashed candidate structures. Find calls calculate the relevant hashes, fetch candidate positions from `mf->hash`, probe through either hash chains or binary trees up to the configured depth, emit ordered `lzma_match` results, and then advance the match-finder position. Skip calls perform the same hash/tree maintenance without recording matches. `normalize()` periodically subtracts a large offset from stored positions to avoid 32-bit overflow.

## Dependencies
Depends on `lz_encoder.h`, `lz_encoder_hash.h`, and `memcmplen.h`. It uses many inline helpers and invariants defined in the LZ encoder header.

## Integration Points
This file is the concrete backend selected by `lz_encoder_prepare()` based on `lzma_match_finder`. The LZ encoder shell and format-specific encoders rely on these functions for all length-distance discovery.

## Risks
This is highly performance-sensitive and invariant-heavy code. Read-ahead, pending bytes during flushes, normalization thresholds, and cyclic-position bookkeeping must all align with the surrounding shell. Debug-only validation in `lzma_mf_find()` catches some corruption of match results, but release builds rely entirely on the core logic.

## Test/Build Signals
Coverage should include every compiled match-finder family, large-offset normalization, flush/restart behavior, and deterministic longest-match extension. Performance regressions are also an important nonfunctional signal here.
