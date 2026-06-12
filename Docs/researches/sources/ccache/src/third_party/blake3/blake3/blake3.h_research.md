# Research: sources/ccache/src/third_party/blake3/blake3/blake3.h
## Purpose
This header is the public C API surface of the bundled BLAKE3 library version 1.8.2.

## Important APIs/Data Structures
It defines version and size constants (`BLAKE3_KEY_LEN`, `BLAKE3_OUT_LEN`, `BLAKE3_BLOCK_LEN`, `BLAKE3_CHUNK_LEN`, `BLAKE3_MAX_DEPTH`), the internal-but-exposed `blake3_chunk_state` and `blake3_hasher` structs, and the functions for init, keyed init, derive-key init, update, finalize, seek-finalize, reset, and optional TBB update.

## Control Flow
The header is declarative. The API shape shows that hashing is incremental, supports keyed and key-derivation modes, and supports extendable output through `blake3_hasher_finalize_seek`.

## Dependencies
It depends only on standard integer/size headers and a portability macro block for symbol visibility across DLL/shared-library scenarios.

## Integration Points
Any ccache code using BLAKE3 links through this API, while the implementation lives in `blake3.c` and optional accelerated source files selected by CMake.

## Risks
The header exposes implementation-detail structs because the hasher is stack-allocated by callers. That makes ABI stability and struct layout part of the public contract.

## Test/Build Signals
The header must compile as both C and C++, and visibility macros must work across Windows and GCC-like toolchains.
