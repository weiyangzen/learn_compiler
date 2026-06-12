# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_compress_internal.h

## Purpose
This internal header is the compression-side spine for cmzstd. It centralizes state layouts, helper inline routines, workspace sizing constants, sequence storage rules, repcode updates, block-format helpers, and matchfinder/compressor dispatch types that are shared across `lib/compress` implementation files. The file is intentionally not a public contract; it exists so the compression `.c` files can share low-level structures without duplicating logic.

## Important APIs/Data Structures
- `SeqDef`, `SeqStore_t`, `ZSTD_SequenceLength`, and `ZSTD_getSequenceLength()` define how literal lengths, offsets, and match lengths are stored, including the single “long length” escape for values exceeding `U16`.
- `ZSTD_hufCTables_t`, `ZSTD_fseCTables_t`, `ZSTD_entropyCTables_t`, and `ZSTD_entropyCTablesMetadata_t` carry current/next entropy tables plus serialized metadata needed by block and superblock emitters.
- `ZSTD_MatchState_t` owns window pointers, hash/chain tables, row-matchfinder fields, dictionary state, parser options, and LDM integration. It is the core mutable state passed into fast and double-fast block compressors.
- `ZSTD_blockState_t`, `ZSTD_compressedBlockState_t`, `ZSTD_window_t`, `ldmState_t`, `ZSTD_CCtx_params_s`, and `ZSTD_CCtx_s` describe the compressor’s long-lived context, including workspace ownership, buffered streaming state, dictionary attachments, and block splitter scratch state.
- `ZSTD_BlockCompressor_f` and `ZSTD_selectBlockCompressor()` define the strategy dispatch point used by higher layers to select a matchfinder/block compressor implementation.
- Sequence/block helpers include `ZSTD_storeSeqOnly()`, `ZSTD_storeSeq()`, `ZSTD_updateRep()`, `ZSTD_newRep()`, `ZSTD_noCompressBlock()`, `ZSTD_rleCompressBlock()`, and `ZSTD_minGain()`.
- Match helpers include `ZSTD_count()`, `ZSTD_count_2segments()`, `ZSTD_selectAddr()`, and multiple hash functions (`ZSTD_hash3Ptr*` through larger-width variants later in the file).

## Control Flow
The header’s runtime behavior is almost entirely in inline helpers:
- Matchfinder implementations call hash helpers, `ZSTD_count*()`, and `ZSTD_storeSeq()` while scanning input. Those routines append literals to `seqStore->lit`, encode offsets as `offBase`, and record long literal/match markers when needed.
- Block compressors and superblock logic call `ZSTD_noCompressBlock()` / `ZSTD_rleCompressBlock()` for fallback encodings and `ZSTD_minGain()` to decide whether compression is worthwhile.
- After sequences are generated, repcode state is advanced through `ZSTD_updateRep()` or `ZSTD_newRep()` using the `offBase` sum type.
- Context setup code elsewhere consumes the type definitions and workspace constants (`ENTROPY_WORKSPACE_SIZE`, `TMP_WORKSPACE_SIZE`, block-split fields, etc.) to size and reset `ZSTD_CCtx`.

## Dependencies
- Pulls in `../common/zstd_internal.h` for core format constants, public enums, entropy declarations, and common helpers.
- Includes `zstd_cwksp.h` for workspace management and `zstd_preSplit.h` for splitter workspace sizing.
- Optionally includes `zstdmt_compress.h` under `ZSTD_MULTITHREAD`.
- Depends on common bit and memory utilities (`bits.h`, `MEM_*`, assertions, `ZSTD_memcpy`, `ZSTD_wildcopy`).

## Integration Points
- Included directly by `zstd_fast.h/.c`, `zstd_double_fast.h/.c`, `zstd_compress_literals.h/.c`, `zstd_compress_sequences.h/.c`, and superblock logic.
- `ZSTD_buildBlockEntropyStats()` is declared here and implemented elsewhere; superblock code uses it to precompute entropy metadata before sub-block emission.
- The `ZSTD_CCtx_s` layout ties this header to reset/init code, dictionary attach/load code, streaming APIs, and matchfinder selection.
- The repcode and sequence encoding conventions here are consumed later by `zstd_compress_sequences.c` when converting `SeqStore_t` into FSE-coded streams.

## Risks
- The file encodes many invariants with `assert()` only. In release builds, malformed caller behavior around capacities, long-length uniqueness, or pointer ranges could become memory corruption instead of loud failures.
- `SeqStore_t` only supports one long literal or match length per block via `longLengthType`/`longLengthPos`; callers must preserve that invariant.
- Pointer arithmetic is pervasive in `ZSTD_count*()`, literal copying, and context window handling. Any stale window bounds or invalid `litLimit` inputs will have broad impact across all matchfinders.
- `ZSTD_CCtx_s` is a very dense internal structure. Layout changes can silently affect reset code, workspace sizing, and dictionary compatibility.
- Branchless helper `ZSTD_selectAddr()` has x86-64 inline assembly on GCC; portability or compiler-behavior changes could alter the intended codegen/perf profile.

## Test/Build Signals
- The file is header-only but packed with `assert()` checks, `ZSTD_STATIC_ASSERT`, and capacity/bounds guards that act as debug-time validation.
- Conditional compilation for `ZSTD_MULTITHREAD`, `ZSTD_TRACE`, sanitizers, and architecture-specific paths indicates this header is exercised across several build variants.
- Helper comments document assumptions that downstream code relies on, such as `offBase` encoding conventions and long-length handling; regressions here will usually surface as compressor/decompressor mismatches or sanitizer failures rather than standalone unit-test failures.
