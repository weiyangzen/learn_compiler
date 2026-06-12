# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/check.c

## Purpose
This C file is the internal dispatch layer for integrity checks. It presents a single implementation point for support queries, check-size lookup, check-state initialization, incremental updates, and finalization across CRC32, CRC64, and SHA-256.

## Important APIs/data structures
Exported functions are `lzma_check_is_supported`, `lzma_check_size`, `lzma_check_init`, `lzma_check_update`, and `lzma_check_finish`. They operate on the internal `lzma_check_state` type declared in the companion internal header.

## Control flow
The file is straightforward switch-driven code. `lzma_check_is_supported` validates the enum range and indexes a compile-time `available_checks` table built from `HAVE_CHECK_*` macros. `lzma_check_size` similarly indexes a frozen size table for check IDs `0..15`. The init/update/finish functions switch on `lzma_check` and route to CRC32, CRC64, or SHA-256 helpers, doing endian conversion on finalized CRC outputs before storing bytes into the state buffer.

## Dependencies
It includes the internal `check.h`, which supplies `lzma_check_state`, SHA helpers, check tables, and endian helpers like `conv32le` and `conv64le`.

## Integration points
The public `api/lzma/check.h` declarations are implemented here. Higher-level stream and block coders depend on these functions to maintain integrity checks during encode/decode.

## Risks
Feature-gated behavior is the main concern: a build without CRC64 or SHA-256 changes support tables and switch coverage. Finalized CRCs are explicitly converted to little endian, so endian helper regressions would corrupt externally visible check bytes.

## Test/build signals
Good signals are support-table correctness for each build configuration, chunked versus one-shot update equivalence, and exact finalized byte layout for CRC32/CRC64. Because this file is small and central, it is a high-value regression target.
