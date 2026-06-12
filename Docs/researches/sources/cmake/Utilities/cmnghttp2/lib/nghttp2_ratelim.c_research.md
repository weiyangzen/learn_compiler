# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_ratelim.c

## Purpose
This file implements a simple token-bucket style rate limiter with integer timestamps, used to cap repeated protocol events such as resets or glitches.

## Important APIs/Data Structures
- `nghttp2_ratelim_init`
- `nghttp2_ratelim_update`
- `nghttp2_ratelim_drain`
- Operates on `nghttp2_ratelim` fields `burst`, `rate`, `val`, and `tstamp`.

## Control Flow
- `init` fills the bucket to `burst`, copies `rate`, and resets `tstamp` to zero.
- `update` ignores repeated timestamps, treats backward-moving timestamps as a one-tick advance, and otherwise computes elapsed time `d`.
- To avoid overflow:
  - if `rate * d` would overflow, it saturates `val` to `burst`,
  - if adding the gain to `val` would overflow, it also saturates to `burst`.
- Otherwise it adds regenerated tokens and clamps to `burst` via `nghttp2_min_uint64`.
- `drain` succeeds only if enough tokens remain; otherwise it returns `-1`.

## Dependencies
- Includes `nghttp2_ratelim.h` and `nghttp2_helper.h`.
- Uses typed min helper from the helper header.

## Integration Points
- Session-level option settings in `nghttp2_option` provide burst/rate pairs that can feed this structure.
- Any code path that wants cheap integer-rate limiting can call `update` on each event source clock tick and `drain` when spending allowance.

## Risks
- Timestamp resolution is assumed to be seconds by the struct comment; callers must use consistent units or the limiter becomes meaningless.
- Backward timestamp handling is intentionally forgiving but may hide clock anomalies by regenerating one tick of credit.
- Saturating to `burst` on overflow avoids wraparound but can over-credit if caller timestamps are wildly wrong.

## Test/Build Signals
- The implementation is small enough that focused unit tests can cover most behavior: equal timestamps, decreasing timestamps, saturation, drain success/failure, and clamp-to-burst behavior.
- Compilation also validates dependence on helper min macros.
