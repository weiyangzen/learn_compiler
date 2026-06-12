# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/easy_encoder_memusage.c

## Purpose
Calculates encoder memory usage corresponding to an easy preset.

## Important APIs/Data Structures
- `lzma_easy_encoder_memusage(uint32_t preset)` is the exported API.
- Uses `lzma_options_easy` and `lzma_raw_encoder_memusage`.

## Control Flow
The function expands the preset with `lzma_easy_preset`, returning `UINT32_MAX` on failure and otherwise returning the raw encoder memory estimate for the resulting filter chain.

## Dependencies
Depends on `easy_preset.h` and the raw-encoder memory estimation API.

## Integration Points
Lets callers budget encoder memory without manually constructing filter chains or stream objects.

## Risks
As with the decoder counterpart, callers must treat `UINT32_MAX` as an error sentinel. Any preset-definition change directly changes this function’s estimates.

## Test/Build Signals
The absence of platform branches makes this a stable wrapper. The principal signal is the preset-to-filter indirection through `lzma_easy_preset`.
