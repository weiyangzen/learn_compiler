# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/easy_decoder_memusage.c

## Purpose
Calculates decoder memory usage corresponding to an easy-encoder preset.

## Important APIs/Data Structures
- `lzma_easy_decoder_memusage(uint32_t preset)` is the exported API.
- Uses `lzma_options_easy` and `lzma_raw_decoder_memusage`.

## Control Flow
The function maps the preset to a derived easy-options structure via `lzma_easy_preset`. If preset resolution fails, it returns `UINT32_MAX`; otherwise it returns the raw decoder memory estimate for the preset’s filter chain.

## Dependencies
Depends on `easy_preset.h` and on the raw-decoder memory-estimation API.

## Integration Points
Used by applications that want to preflight memory budgets for decoding content produced with a given easy preset.

## Risks
The sentinel failure value is numeric rather than an `lzma_ret`, so callers must interpret it correctly. Accuracy also depends on the preset remaining a thin wrapper around a stable filter chain.

## Test/Build Signals
No special build branches are present. The return type and `UINT32_MAX` failure convention are the main API signal.
