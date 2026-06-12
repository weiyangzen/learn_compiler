# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/easy_encoder.c

## Purpose
Initializes a streaming `.xz` encoder using a single preset number instead of an explicit filter chain.

## Important APIs/Data Structures
- `lzma_easy_encoder(lzma_stream *strm, uint32_t preset, lzma_check check)` is the exported API.
- Uses temporary `lzma_options_easy opt_easy`.

## Control Flow
The function resolves the preset through `lzma_easy_preset`. If the preset is valid, it forwards the derived filters plus requested check type to `lzma_stream_encoder`.

## Dependencies
Depends on `easy_preset.h` and the standard stream encoder setup API.

## Integration Points
This is the streaming counterpart to `easy_buffer_encoder.c`, providing the most convenient entry point for common `.xz` encoding use.

## Risks
Preset translation is intentionally opinionated, so any future expansion of “easy” presets changes the actual filter configuration selected here.

## Test/Build Signals
No target-specific behavior is present. Invalid presets are normalized to `LZMA_OPTIONS_ERROR`.
