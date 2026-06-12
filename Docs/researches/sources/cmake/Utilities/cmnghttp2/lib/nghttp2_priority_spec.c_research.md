# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_priority_spec.c

## Purpose
This file implements small helpers around the public `nghttp2_priority_spec` structure: initialization, detection of the default state, and clamping of weight into the protocol-legal range.

## Important APIs/Data Structures
- `nghttp2_priority_spec_init`
- `nghttp2_priority_spec_default_init`
- `nghttp2_priority_spec_check_default`
- `nghttp2_priority_spec_normalize_weight`
- Operates on fields `stream_id`, `weight`, and `exclusive` of `nghttp2_priority_spec`.

## Control Flow
- `init` assigns the given stream dependency, weight, and normalizes `exclusive` to a boolean.
- `default_init` writes the library-defined default dependency state: stream `0`, `NGHTTP2_DEFAULT_WEIGHT`, non-exclusive.
- `check_default` compares against that exact default tuple.
- `normalize_weight` clamps values below `NGHTTP2_MIN_WEIGHT` or above `NGHTTP2_MAX_WEIGHT`.

## Dependencies
- Includes `nghttp2_priority_spec.h`.
- Uses public constants and struct definitions from `nghttp2/nghttp2.h`.

## Integration Points
- Frame construction or public API adapters can use these helpers before submitting PRIORITY or HEADERS frames.
- `check_default` gives callers a cheap way to omit default priority signaling or storage.

## Risks
- Only weight normalization happens here; stream ID validity is left to callers.
- If the public constants change, all callers expect these helpers to remain aligned with the new range/default semantics.

## Test/Build Signals
- Build coverage is strong because these are small, directly linked helpers.
- Useful tests include boundary weights, default detection, and exclusive flag normalization.
