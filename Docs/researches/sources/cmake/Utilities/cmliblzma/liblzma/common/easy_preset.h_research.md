# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/easy_preset.h

## Purpose
Declares the internal structure and helper used to expand easy presets into a filter chain plus persistent option storage.

## Important APIs/Data Structures
- `lzma_options_easy` bundles `filters[LZMA_FILTERS_MAX + 1]` and `lzma_options_lzma opt_lzma`.
- Declares `bool lzma_easy_preset(lzma_options_easy *easy, uint32_t preset)`.

## Control Flow
No runtime logic exists here. The struct layout exists so preset-derived filter options remain valid across stream operations such as flushes.

## Dependencies
Depends on `common.h` for filter and option type definitions.

## Integration Points
Included by all easy-wrapper source files: streaming encoder, buffer encoder, and encoder/decoder memusage helpers.

## Risks
The comments note that more filters may be added later and that the struct is not ready for public API exposure. Any expansion must preserve current callers’ assumptions about option lifetime.

## Test/Build Signals
The header documents that filter storage persistence is needed for operations like `LZMA_FULL_FLUSH`, which is the key design signal behind the struct.
