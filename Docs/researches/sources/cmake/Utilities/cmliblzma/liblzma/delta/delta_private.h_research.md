# Research: sources/cmake/Utilities/cmliblzma/liblzma/delta/delta_private.h

## Purpose
Defines the private in-memory state for Delta encoding/decoding and declares the shared internal initializer used by both directions.

## Important APIs/Data Structures
- `lzma_delta_coder`: private state containing the next filter, configured distance, current circular-buffer position, and 256-byte history buffer.
- `lzma_delta_coder_init()`: internal initializer declaration shared by encoder and decoder.

## Control Flow
No top-level control flow lives here. The struct layout determines how `delta_encoder.c`, `delta_decoder.c`, and `delta_common.c` mutate shared state across byte-processing loops.

## Dependencies
Includes `delta_common.h` for the base Delta declarations and common types.

## Integration Points
This header is the glue between the shared Delta shell in `delta_common.c` and the direction-specific transformation code.

## Risks
Because `pos` is an 8-bit index and `history` is fixed to `LZMA_DELTA_DIST_MAX`, correctness depends on the common initializer enforcing distance bounds consistently.

## Test/Build Signals
No standalone runtime tests target this header, but any ABI/layout regression would show up immediately in Delta round-trip failures.
