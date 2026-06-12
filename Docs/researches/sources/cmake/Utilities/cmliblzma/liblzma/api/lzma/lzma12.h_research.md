# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/lzma12.h

## Purpose
This header defines the LZMA1, extended LZMA1, and LZMA2 filter IDs plus the shared options and capability queries used to configure those filters. It contains the most important compression-tuning surface in liblzma.

## Important APIs/data structures
Key filter IDs are `LZMA_FILTER_LZMA1`, `LZMA_FILTER_LZMA1EXT`, and `LZMA_FILTER_LZMA2`. Tuning enums include `lzma_match_finder` and `lzma_mode`. The main options struct is `lzma_options_lzma`, carrying dictionary sizing, preset dictionary pointers, `lc/lp/pb`, mode, `nice_len`, match finder, search depth, and the `ext_*` fields for `LZMA_FILTER_LZMA1EXT`. Important helpers are `lzma_mf_is_supported`, `lzma_mode_is_supported`, macro `lzma_set_ext_size`, and `lzma_lzma_preset`.

## Control flow
Callers typically fill or preset an `lzma_options_lzma`, insert it into a filter chain, and then initialize raw/block/container coders through other headers. For `LZMA_FILTER_LZMA1EXT`, the `ext_flags` and split uncompressed-size fields alter decode validation rules around end markers.

## Dependencies
This header depends on `lzma_vli`, `lzma_bool`, and container preset flags from `container.h`. It is consumed via the generic filter-chain APIs in `filter.h`.

## Integration points
`container.h` easy/preset encoders are built around these options. `filter.h` uses the IDs and option struct in raw/property serialization flows, and BCJ or Delta filters can be chained around these core LZMA filters.

## Risks
Many fields are interdependent: `lc + lp <= 4`, dictionary size influences memory heavily, and high `depth` values can create denial-of-service-style slowdowns on hostile input. Preset dictionaries are also only safe in specific raw-use scenarios according to the comments.

## Test/build signals
Good signals include preset generation, support-query accuracy, option-validation failures, LZMA1EXT end-marker edge cases, and cross-checks between memory estimates and real encoder initialization behavior.
