# Research: sources/cmake/Utilities/cmliblzma/liblzma/delta/delta_common.c

## Purpose
Implements the shared allocation, initialization, teardown, and option validation used by both Delta encoder and Delta decoder filters.

## Important APIs/Data Structures
- `lzma_delta_coder_init()`: shared initializer for Delta filter instances.
- `lzma_delta_coder_memusage()`: validates options and reports the coder footprint.
- `delta_coder_end()`: shared teardown hook.
- `lzma_delta_coder` from `delta_private.h`: stores the next filter, distance, position, and 256-byte history buffer.

## Control Flow
Initialization allocates the coder if needed, validates `lzma_options_delta`, copies the byte-distance parameter, resets position/history, and initializes the next filter in the chain through `lzma_next_filter_init()`.

## Dependencies
Depends on `delta_common.h`, `delta_private.h`, and shared filter-chain helpers from liblzma common code.

## Integration Points
Both `delta_encoder.c` and `delta_decoder.c` call this to avoid duplicating the common filter-shell logic. The returned `next` chain makes Delta composable with other raw filters.

## Risks
Option validation is strict: unsupported delta type or out-of-range distance returns `UINT64_MAX` from the memusage helper and becomes `LZMA_OPTIONS_ERROR` at init time. Because the history buffer is stateful, accidental reuse without reset would corrupt output.

## Test/Build Signals
This file is exercised through both encoder and decoder paths. The main build signal is that Delta support is compiled in; the main behavioral signals are option-boundary and reset-state tests.
