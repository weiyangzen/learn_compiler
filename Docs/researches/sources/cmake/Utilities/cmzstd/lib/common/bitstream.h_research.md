# Research: sources/cmake/Utilities/cmzstd/lib/common/bitstream.h

## Purpose

`bitstream.h` implements Zstandard's small, inline bitstream read/write layer used by FSE and Huffman coding. It supports reverse-direction bit packing, buffered flushing into caller-provided memory, and backward bitstream decoding with explicit refill status tracking.

## Important APIs and Data Structures

The key types are `BIT_CStream_t` for encoding and `BIT_DStream_t` for decoding. Important APIs include `BIT_initCStream()`, `BIT_addBits()`, `BIT_addBitsFast()`, `BIT_flushBits()`, `BIT_closeCStream()`, `BIT_initDStream()`, `BIT_readBits()`, `BIT_readBitsFast()`, `BIT_reloadDStream()`, and `BIT_endOfDStream()`. `BIT_DStream_status` reports `unfinished`, `endOfBuffer`, `completed`, or `overflow`.

## Control Flow

On the encode side, callers initialize a stream over a destination buffer, append bit fields into `bitContainer`, flush whole bytes to memory, and finalize by writing an end marker bit before `BIT_closeCStream()` checks for overflow. On the decode side, `BIT_initDStream()` loads the trailing bytes of the bitstream, validates the end marker, and seeds `bitsConsumed`. Readers then use `BIT_lookBits*()`/`BIT_readBits*()` and periodically call `BIT_reloadDStream()` to pull more source bytes as the backward-reading window advances. The file provides both safe and fast variants depending on whether the caller can guarantee preconditions.

## Dependencies

The file includes `mem.h`, `compiler.h`, `debug.h`, `error_private.h`, and `bits.h`, and conditionally includes intrinsic headers for BMI/BMI2 paths. It uses `MEM_readLEST`, `MEM_writeLEST`, `ERROR(...)`, `UNLIKELY`, and `ZSTD_highbit32`.

## Integration Points

This header is a core substrate for entropy coding in Zstandard. `entropy_common.c`, FSE code, and HUF code all depend on the exact packing semantics here. Because the implementation is header-only and aggressively inlined, it is designed to be included directly in hot translation units rather than wrapped behind a separate object file.

## Risks

The API exposes both checked and unchecked operations, so misuse of `Fast` variants can cause silent corruption. Buffer-limit handling is intentionally minimal on the write side until close time, and decode correctness depends on the end-marker convention and exact reverse-order semantics. Changes here can break all entropy-coded formats at once.

## Test/Build Signals

Strong signals are round-trip encode/decode tests for FSE/HUF users, negative tests for malformed or truncated bitstreams, and sanitizer coverage around boundary conditions like tiny buffers, short streams, and near-overflow bit counts. Cross-platform builds are also useful because the code relies on word-size-sensitive constants and optional intrinsics.
