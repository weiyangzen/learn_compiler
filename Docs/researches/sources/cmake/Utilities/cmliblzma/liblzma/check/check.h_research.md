# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/check.h

## Purpose
This internal header defines the checksum implementation interface used inside liblzma. It hides algorithm-specific state, chooses the best available SHA-256 backend, exposes CRC tables, and provides the common `lzma_check_state` abstraction consumed by `check.c`.

## Important APIs/data structures
Key pieces are the backend-selection macros `HAVE_INTERNAL_SHA256` and `LZMA_SHA256FUNC`, the alias type `lzma_sha256_state`, and the internal struct `lzma_check_state` with `buffer` and `state` unions. It declares `lzma_crc32_table`, `lzma_crc64_table`, `lzma_check_init`, `lzma_check_update`, `lzma_check_finish`, and SHA helper functions or inline wrappers.

## Control flow
The file’s main logic is compile-time backend selection. If external SHA-256 APIs are missing, it forces the internal implementation. Otherwise it maps platform-specific names into uniform wrappers. It also chooses `LZMA_CHECK_BEST`, preferring SHA-256 over CRC64 over CRC32 for Index hashing reliability.

## Dependencies
It includes `common.h` plus optional system SHA headers such as CommonCrypto or BSD SHA headers depending on configuration macros.

## Integration points
`check.c` directly uses this header. The ARM64 CRC path and other low-level checksum code depend on the tables and helper contracts exposed here. Public `api/lzma/check.h` sits on top of these internals.

## Risks
The backend matrix is large and platform-specific. Wrong macro detection can silently select missing or ABI-incompatible SHA routines. The `HAVE_SMALL` split for CRC tables also changes initialization requirements and memory layout.

## Test/build signals
Build signals matter most: each SHA backend combination and the small/normal CRC table modes need compilation coverage. Runtime tests should confirm wrapper equivalence across backends and correct behavior for very large SHA-256 updates on platforms like Darwin where the external API uses `uint32_t` sizes.
