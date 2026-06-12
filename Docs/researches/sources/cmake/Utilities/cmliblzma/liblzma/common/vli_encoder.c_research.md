# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/vli_encoder.c

## Purpose
Encodes liblzma variable-length integers into their compact byte representation, again supporting both one-shot and incremental output modes.

## Important APIs/Data Structures
- `lzma_vli_encode()`: exported encoder that updates output position and optional incremental `vli_pos` state.

## Control Flow
The function selects single-call or streaming mode based on whether `vli_pos` is `NULL`, validates bounds, shifts away already-emitted 7-bit groups, and writes continuation bytes until the final byte fits below `0x80`. In incremental mode it can return early with partial progress when the output buffer fills.

## Dependencies
Depends only on `common.h` for VLI limits and return codes.

## Integration Points
Shared by any metadata encoder that must write VLIs, especially Index and Block-related serializers.

## Risks
Single-call mode assumes the caller reserved enough output and treats exhaustion as `LZMA_PROG_ERROR`; streaming mode reports a resumable condition instead. That difference is easy for callers to misuse. The function also relies on callers never passing VLIs larger than `LZMA_VLI_MAX`.

## Test/Build Signals
Round-trip tests against `lzma_vli_decode()` are the main signal. Boundary tests for `LZMA_VLI_MAX`, partial-buffer incremental writes, and exact byte counts matter more than build-time complexity here.
