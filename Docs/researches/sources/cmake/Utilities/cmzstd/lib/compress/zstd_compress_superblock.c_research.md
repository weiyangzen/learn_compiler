# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_compress_superblock.c

## Purpose
This file implements superblock compression when the encoder targets a compressed block size smaller than the input block size. It precomputes entropy once, then splits a source block into multiple compressed sub-blocks that reuse the same entropy where possible.

## Important APIs/Data Structures
- `ZSTD_compressSubBlock_literal()` compresses a sub-block’s literals section using prebuilt Huffman metadata and optionally writes the Huffman description.
- `ZSTD_compressSubBlock_sequences()` compresses a sub-block’s sequences section using prebuilt FSE metadata and optionally writes FSE table headers.
- `ZSTD_compressSubBlock()` wraps those two sections and emits the block header.
- Estimation helpers `ZSTD_estimateSubBlockSize_literal()`, `ZSTD_estimateSubBlockSize_symbolType()`, `ZSTD_estimateSubBlockSize_sequences()`, and `ZSTD_estimateSubBlockSize()` forecast sub-block cost before splitting.
- Split helpers `countLiterals()` and `sizeBlockSequences()` determine how many sequences to place in each sub-block.
- `ZSTD_compressSubBlock_multi()` is the main splitter/emitter.
- `ZSTD_compressSuperBlock()` is the public entry point. It first calls `ZSTD_buildBlockEntropyStats()` and then delegates to the multi-sub-block compressor.

## Control Flow
- `ZSTD_compressSuperBlock()` builds block-level entropy stats from the current `seqStore`, previous block entropy, and context parameters.
- `ZSTD_compressSubBlock_multi()` estimates the full-block compressed size. If the estimate exceeds source size, it bails out early so the caller can fall back to an uncompressed block.
- For each non-final sub-block candidate, it chooses a sequence count with `sizeBlockSequences()`, counts matching literals, computes decompressed size, and attempts `ZSTD_compressSubBlock()`.
- Successful sub-blocks commit their sizes and advance `ip`, literal pointers, code-table pointers, and entropy-write flags. Failed or unprofitable attempts are implicitly coalesced into later work.
- The last remaining span is compressed as one final sub-block if profitable; otherwise trailing bytes are emitted as a raw block with `ZSTD_noCompressBlock()`.
- If entropy tables were never emitted despite metadata requiring them, the whole superblock attempt is cancelled by returning `0`.

## Dependencies
- Includes its own header plus `zstd_internal.h`, `hist.h`, `zstd_compress_internal.h`, `zstd_compress_sequences.h`, and `zstd_compress_literals.h`.
- Depends on Huffman/FSE metadata prepared elsewhere, sequence lengths from `ZSTD_getSequenceLength()`, and block-state repcode updates from `ZSTD_updateRep()`.
- Uses common format helpers, history counters, and error/trace macros extensively.

## Integration Points
- Called from the higher-level compressor only when `targetCBlockSize` mode is active.
- Consumes `ZSTD_CCtx` members: `seqStore`, `blockState.prevCBlock`, `blockState.nextCBlock`, `appliedParams`, `tmpWorkspace`, `tmpWkspSize`, and `bmi2`.
- Reuses literal and sequence encoders from the dedicated `.c` modules rather than reimplementing entropy coding.
- Preserves/updates next-block entropy and repcode state so later blocks can continue compression correctly.

## Risks
- This file carries compatibility workarounds for legacy decoder bugs (`<=1.3.4` NCount/body size issue and `<=1.4.0` short-sequences-section issue). Refactoring around those checks can reintroduce cross-version decode failures.
- Header-size estimation for literals intentionally over-approximates when entropy tables are written. If the estimate is wrong, the code falls back to raw literals; this protects correctness but affects compression ratio.
- The split heuristic is approximate. Poor estimates can cause repeated failed sub-block attempts or suboptimal size distribution.
- The function returns `0` both for “not compressible/profitable” and some internal fallback cases, so callers must interpret it as “emit regular alternative” rather than a hard error.
- When some tail data is emitted raw, repcodes must be regenerated from committed sequences only; that state reconstruction is subtle and easy to break.

## Test/Build Signals
- The file contains many assertions about literal sums, sub-block sizes, and pointer advancement.
- Legacy decoder compatibility comments are strong signals that regression tests should include older zstd decoders or corpus fixtures exercising tiny entropy headers.
- Build/runtime behavior depends on `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`, BMI2, and target compressed-block size settings, so coverage should span those compile/runtime dimensions.
