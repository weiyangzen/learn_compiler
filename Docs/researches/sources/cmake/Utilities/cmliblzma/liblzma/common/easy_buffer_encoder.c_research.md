# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/easy_buffer_encoder.c

## Purpose
Provides a one-shot `.xz` stream encoder that accepts an “easy preset” instead of an explicit filter chain.

## Important APIs/Data Structures
- `lzma_easy_buffer_encode(uint32_t preset, lzma_check check, ...)` is the exported API.
- Uses temporary `lzma_options_easy opt_easy`.

## Control Flow
The function resolves the caller’s preset through `lzma_easy_preset`. On success, it forwards the derived filter chain and requested integrity check to `lzma_stream_buffer_encode`.

## Dependencies
Depends on `easy_preset.h`, and transitively on the raw and stream encoder stack behind `lzma_stream_buffer_encode`.

## Integration Points
This is the convenience entry point for callers who want one-shot encoding without manually constructing filter arrays.

## Risks
Its behavior is only as stable as the preset mapping in `easy_preset.c`; changing preset semantics changes this API’s effective compression format.

## Test/Build Signals
No platform-specific branches exist here. The key signal is that preset validation errors are surfaced as `LZMA_OPTIONS_ERROR`.
