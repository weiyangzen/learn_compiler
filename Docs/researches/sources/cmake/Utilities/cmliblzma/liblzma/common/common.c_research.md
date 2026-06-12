# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/common.c

## Purpose
Defines core liblzma runtime helpers: version queries, allocator wrappers, coder lifecycle helpers, the `lzma_code` dispatch loop, and memory/check/progress query APIs.

## Important APIs/Data Structures
- Public APIs: `lzma_version_number`, `lzma_version_string`, `lzma_code`, `lzma_end`, `lzma_get_progress`, `lzma_get_check`, `lzma_memusage`, `lzma_memlimit_get`, `lzma_memlimit_set`.
- Internal helpers: `lzma_alloc`, `lzma_alloc_zero`, `lzma_free`, `lzma_bufcpy`, `lzma_next_filter_init`, `lzma_next_filter_update`, `lzma_next_end`, `lzma_strm_init`.
- Operates on `lzma_stream` and `lzma_internal`.

## Control Flow
`lzma_code` validates stream state and action sequencing, delegates work to `strm->internal->next.code`, updates buffer pointers and totals, then translates backend returns into stream-level state transitions (`ISEQ_RUN`, flush states, finish, end, or error). The allocator and next-coder helpers abstract memory ownership and filter-chain lifecycle across the entire library.

## Dependencies
Depends on `common.h` for all core internal definitions and public ABI macros.

## Integration Points
This file is central infrastructure used by almost every encoder/decoder/filter in liblzma. Higher-level setup macros in `common.h` eventually land here.

## Risks
This is a high-blast-radius component: action-state validation, fatal/nonfatal return handling, and ownership cleanup must remain consistent across all coders. Small changes can break every streaming API entry point.

## Test/Build Signals
Includes Linux symbol-version compatibility aliases, reserved-field validation for forward ABI safety, and special handling for internal pseudo-return codes like `LZMA_TIMED_OUT` and `LZMA_SEEK_NEEDED`.
