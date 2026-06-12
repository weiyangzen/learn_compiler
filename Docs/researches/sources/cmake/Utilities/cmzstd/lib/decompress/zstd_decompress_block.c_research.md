# Research: sources/cmake/Utilities/cmzstd/lib/decompress/zstd_decompress_block.c

## Purpose
This file implements decompression of compressed zstd blocks after the outer frame code has identified a `bt_compressed` block. It decodes literals, reconstructs FSE tables for sequence streams, executes literal/match sequences against prefix or external-dictionary history, and returns the uncompressed block bytes to the caller.

## Important APIs/data structures
- Main entry points:
  - `ZSTD_getcBlockSize()` parses a 3-byte block header.
  - `ZSTD_decodeSeqHeaders()` decodes sequence counts and sequence-table encodings.
  - `ZSTD_buildFSETable()` constructs FSE decode tables for LL/ML/OF streams.
  - `ZSTD_decompressBlock_internal()` is the real block decompressor.
  - `ZSTD_decompressBlock()` / `_deprecated()` are compatibility wrappers.
- Literal state in `ZSTD_DCtx`:
  - `litPtr`, `litSize`, `litBuffer`, `litBufferEnd`, `litExtraBuffer`, `litBufferLocation`.
- Sequence decode structures:
  - `seq_t` for one decoded sequence (`litLength`, `matchLength`, `offset`).
  - `ZSTD_fseState` and `seqState_t` for bitstream/FSE decode state and repcode tracking.
- Precomputed fallback tables:
  - `LL_defaultDTable`, `OF_defaultDTable`, `ML_defaultDTable`.

## Control flow
- `ZSTD_decompressBlock_internal()` first rejects overlarge compressed blocks, then calls `ZSTD_decodeLiteralsBlock()` to parse the literals section.
- `ZSTD_decodeLiteralsBlock()` handles all four literal encodings:
  - `set_compressed` and `set_repeat` Huffman-decompress literals into either destination-adjacent memory or `litExtraBuffer`,
  - `set_basic` points into or copies raw literals,
  - `set_rle` materializes repeated literals.
  The helper `ZSTD_allocateLiteralsBuffer()` decides whether literals live in `dst`, in the scratch extra buffer, or split across both to avoid stomping output/history.
- After literals, `ZSTD_decodeSeqHeaders()` parses the number of sequences and the encoding mode for literal lengths, offsets, and match lengths. `ZSTD_buildSeqTable()` then selects:
  - RLE table,
  - default table,
  - repeated table from prior state,
  - or builds a fresh FSE table from normalized counts.
- The execution phase chooses one of several sequence decoders:
  - short/general decoders,
  - split-literal-buffer variants,
  - “long offset / prefetch” decoders for cold dictionaries or history likely to miss cache.
  Runtime dispatch depends on BMI2 support, history size, offset table characteristics, and heuristic long-offset share.
- Sequence execution copies literals first, then match bytes from either current prefix history or external-dictionary history. Fast paths rely on wildcopy/overlap helpers; slow paths (`ZSTD_execSequenceEnd*`) guard end-of-buffer and overlap edge cases.
- After all sequences, the code flushes remaining literals, updates repetition offsets in `dctx->entropy.rep`, and returns the decompressed block size.
- `ZSTD_checkContinuity()` updates prefix/extDict pointers when the caller’s destination buffer is not contiguous with the prior output segment.

## Dependencies
- Common helpers: `zstd_deps.h`, `compiler.h`, `cpu.h`, `mem.h`, `bits.h`, `zstd_internal.h`.
- Entropy backends: `fse.h`, `huf.h`.
- Shared decompression state and dictionary contracts: `zstd_decompress_internal.h`, `zstd_ddict.h`, `zstd_decompress_block.h`.

## Integration points
- `zstd_decompress.c` calls `ZSTD_decompressBlock_internal()` from both single-pass and streaming frame decoders.
- The file reads and mutates `ZSTD_DCtx` fields initialized elsewhere, especially entropy tables, repcodes, literal buffers, and history pointers.
- Dictionary-prepared entropy tables from `DDict` or raw dictionaries are reused here via repeated literal/FSE modes and the shared `dctx->entropy` tables.
- Runtime CPU feature detection from the context (`ZSTD_DCtx_get_bmi2()`) selects BMI2-specialized table construction and sequence-decoder variants.

## Risks
- Safety depends on many pointer-range invariants. Literal splitting, overlap copy, and extDict prefix stitching are correctness-critical and easy to regress.
- Repeated entropy modes (`set_repeat`) require valid prior state; calling into block decompression without proper frame/dictionary initialization can surface `dictionary_corrupted` errors.
- Decoder selection is heuristic-driven. Cold-dictionary and long-offset paths aim at performance, but they increase branching complexity and platform variance.
- 32-bit behavior is special-cased for long offsets and address-space overflow, so changes must be audited on both 32-bit and 64-bit assumptions.
- `dst == NULL` is only tolerated for empty-literal/empty-sequence cases; most block content requires valid writable output capacity.

## Test/build signals
- The file contains many internal assertions and explicit corruption checks around literal headers, FSE normalized counts, offset bounds, and end-of-bitstream conditions.
- Build flags materially alter code shape: `DYNAMIC_BMI2`, `HUF_FORCE_DECOMPRESS_X2`, `ZSTD_FORCE_DECOMPRESS_SEQUENCES_SHORT`, `ZSTD_FORCE_DECOMPRESS_SEQUENCES_LONG`, and fuzzing validation macros.
- The presence of separate fast/slow paths, split-buffer variants, and prefetch decoders suggests performance-sensitive benchmarking and fuzz coverage are important validation signals.
- Static default FSE tables and workspace-size assertions indicate there are fixed layout assumptions that should be preserved by tests or ABI checks.
