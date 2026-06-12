# Research: sources/cmake/Utilities/cmliblzma/liblzma/delta/delta_encoder.c

## Purpose
Implements the Delta filter encoder, converting byte streams into delta-coded form either directly into the output buffer or in place after a downstream filter emits data.

## Important APIs/Data Structures
- `lzma_delta_encoder_init()`: installs Delta encode callbacks into a filter slot.
- `lzma_delta_props_encode()`: serializes `lzma_options_delta` into the 1-byte property field.
- `copy_and_encode()` / `encode_in_place()`: the two transformation modes depending on chain position.
- `delta_encoder_update()`: forwards downstream filter updates while refusing Delta option changes.

## Control Flow
If Delta is the outermost encoder filter (`next.code == NULL`), `delta_encode()` copies input to output while applying the delta transform. Otherwise it asks the next filter to encode first and then rewrites the newly produced output bytes in place. The function returns `LZMA_STREAM_END` only when non-`RUN` action reaches end of input in the direct-copy mode.

## Dependencies
Depends on `delta_encoder.h`, `delta_private.h`, and the shared initializer from `delta_common.c`.

## Integration Points
Fits into liblzma’s raw encoder stack as a normal filter. The update hook intentionally ignores Delta option changes and only forwards updates to deeper filters.

## Risks
Mid-stream Delta parameter changes are silently unsupported by design, which callers might misread if they expect full `lzma_filters_update()` semantics. The in-place mode assumes the output range from the next filter can be safely rewritten byte-for-byte.

## Test/Build Signals
Round-trip tests with the decoder and property encode/decode tests are the main signals. The file also exercises both “direct” and “chained” filter positions, which should be covered separately.
