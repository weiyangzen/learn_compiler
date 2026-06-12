# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_ratelim.h

## Purpose
This header defines a small token-bucket rate-limiter struct and its procedural API.

## Important APIs/Data Structures
- `struct nghttp2_ratelim` with:
  - `burst`: capacity ceiling,
  - `rate`: tokens regenerated per timestamp unit,
  - `val`: currently available tokens,
  - `tstamp`: last timestamp seen.
- Declares `nghttp2_ratelim_init`, `nghttp2_ratelim_update`, and `nghttp2_ratelim_drain`.

## Control Flow
- No logic is implemented here, but the field comments define the intended state machine: update from a second-resolution clock, then drain available allowance.

## Dependencies
- Includes public `nghttp2/nghttp2.h` for fixed-width integer types.

## Integration Points
- Option parsing and session runtime code can use this struct directly without additional heap allocation.
- The API is generic enough for multiple independent event categories.

## Risks
- The comment-defined second-resolution contract must match the timestamps callers pass.
- Because fields are exposed, callers can mutate `val` or `tstamp` directly and bypass invariants enforced by the implementation.

## Test/Build Signals
- Compilation is straightforward.
- Runtime validation belongs to the implementation tests and the session behaviors that use the limiter.
