# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/filter_common.c

## Purpose
Holds encoder/decoder-neutral filter-chain utilities: option copying/freeing, chain validation, raw coder assembly, and rough memory-usage calculation.

## Important APIs/Data Structures
- `features[]`: compile-time capability table describing option struct size, placement constraints, and size-changing behavior per filter ID.
- `lzma_filters_copy()` and `lzma_filters_free()`: deep-copy and release `lzma_filter` arrays.
- `lzma_validate_chain()`: enforces chain shape constraints such as filter count, last-filter validity, and number of size-changing filters.
- `lzma_raw_coder_init()` and `lzma_raw_coder_memusage()`: generic helpers used by both encoder and decoder sides.

## Control Flow
The file first uses `features[]` to resolve filter metadata. Copying allocates option blocks by the recorded struct size and never mutates the caller’s destination on partial failure. Validation walks the chain once, tracking whether another non-last filter is still allowed and whether the last encountered filter can legally terminate the chain. Raw coder initialization then builds a temporary `lzma_filter_info` array, reversing order for encoders, and delegates actual chain construction to `lzma_next_filter_init()`. Memory estimation validates the chain again and sums per-filter `memusage()` callbacks or a 1 KiB fallback for trivially-small filters.

## Dependencies
Depends on `filter_common.h` and generic allocation, VLI, and coder helpers from liblzma common infrastructure. It does not know concrete codec implementations; those are injected via `lzma_filter_find`.

## Integration Points
This file is the shared substrate behind `filter_decoder.c`, `filter_encoder.c`, and the raw buffer wrappers. Any filter added to liblzma must be represented consistently here and in the side-specific registries.

## Risks
The `features[]` table is a hard-coded compatibility contract: if a filter’s option size or chaining rules diverge from reality, copy, validation, and memory accounting all become wrong together. The 1 KiB fallback for filters without a `memusage()` callback is intentionally approximate, so callers should not treat the result as exact memory telemetry.

## Test/Build Signals
Extensive assertions guard filter-count and cleanup invariants. The many `#if HAVE_ENCODER_* / HAVE_DECODER_*` branches make build configuration a real behavior input; unsupported filters surface as `LZMA_OPTIONS_ERROR` or `UINT64_MAX`.
