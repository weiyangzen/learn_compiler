# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/easy_preset.c

## Purpose
Maps liblzma “easy” presets to a concrete internal filter chain, currently always an `LZMA2` filter with preset-derived LZMA options.

## Important APIs/Data Structures
- `lzma_easy_preset(lzma_options_easy *opt_easy, uint32_t preset)` is the internal helper API.
- Fills `opt_easy->opt_lzma` and `opt_easy->filters`.

## Control Flow
The function delegates preset decoding to `lzma_lzma_preset`. On success it installs a two-entry filter array: `LZMA_FILTER_LZMA2` followed by `LZMA_VLI_UNKNOWN` terminator.

## Dependencies
Depends on `easy_preset.h` and on the LZMA preset logic behind `lzma_lzma_preset`.

## Integration Points
This is the common translator used by all “easy” encoder and memusage wrappers.

## Risks
The abstraction is deliberately narrow today. If future easy presets gain multi-filter behavior, every caller that assumes a single LZMA2 filter would need review.

## Test/Build Signals
The file is small, but it encodes a policy decision: easy presets currently mean LZMA2 in `.xz`, not arbitrary filter combinations.
