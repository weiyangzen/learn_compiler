# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_header_decoder.c

## Purpose
Decodes and validates an `.xz` Block Header, including CRC32, VLI fields, filter flags, and padding.

## Important APIs/Data Structures
- `lzma_block_header_decode(...)` is the exported API.
- Populates an `lzma_block` provided by the caller, especially `compressed_size`, `uncompressed_size`, and `filters`.

## Control Flow
The function initializes the filter array, normalizes supported `lzma_block` version values, validates header size and check ID, verifies the header CRC32, rejects unsupported flag bits, decodes optional compressed and uncompressed sizes as VLIs, decodes each filter’s flags, and finally requires zero padding through the end of the header area.

## Dependencies
Depends on `common.h` for VLI and filter helpers and on `check.h` for CRC32 verification.

## Integration Points
This is the format parser that feeds `lzma_block_decoder_init` and higher-level stream decoders when they encounter Block Headers.

## Risks
It treats malformed headers conservatively, but the boundary between `LZMA_DATA_ERROR` and `LZMA_OPTIONS_ERROR` is semantically important for callers. Filter-option allocations must also be cleaned on partial failure, which the implementation handles explicitly.

## Test/Build Signals
Contains a fuzzing-specific conditional that can bypass CRC failure returns under `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`, which is the clearest build-mode signal in the file.
