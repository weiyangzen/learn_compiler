# Research: sources/bpf-next/lib/zstd/compress/zstd_compress.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/lib/zstd/compress/zstd_compress.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/lib/zstd/compress/zstd_compress.c/chunk-bd5876f0d068-00001-of-00002_research.md` |
| 2 | 262144-337333 | `Docs/researches/chunks/sources/bpf-next/lib/zstd/compress/zstd_compress.c/chunk-bd5876f0d068-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bd5876f0d068-00001-of-00002`

## `sources/bpf-next/lib/zstd/compress/zstd_compress.c`

Partial view of the main Zstandard compression implementation, covering context creation/reset, parameter handling, block compression, entropy coding, dictionary/CDict handling, and much of streaming initialization.

**Purpose**
This file is the central compressor coordinator: it owns `ZSTD_CCtx`/`ZSTD_CStream` lifecycle, applies compression parameters, allocates workspaces, builds match/sequence stores, writes frame and block headers, compresses literals/sequences with HUF/FSE, and integrates dictionaries, long-distance matching, block splitting, external sequence producers, and CDicts.

**Important Symbols And Configuration**
- Context APIs: `ZSTD_createCCtx()`, `ZSTD_createCCtx_advanced()`, `ZSTD_initStaticCCtx()`, `ZSTD_freeCCtx()`, `ZSTD_sizeof_CCtx()`.
- Parameter APIs: `ZSTD_CCtxParams_init()`, `ZSTD_CCtx_setParameter()`, `ZSTD_CCtxParams_setParameter()`, `ZSTD_cParam_getBounds()`, `ZSTD_checkCParams()`, `ZSTD_adjustCParams()`.
- Compression entry points: `ZSTD_compress()`, `ZSTD_compressCCtx()`, `ZSTD_compress_usingDict()`, `ZSTD_compress_advanced()`, `ZSTD_compressBegin*()`, `ZSTD_compressContinue()`, `ZSTD_compressEnd()`, `ZSTD_compressBlock()`.
- Dictionary APIs: `ZSTD_createCDict*()`, `ZSTD_initStaticCDict()`, `ZSTD_freeCDict()`, `ZSTD_compress_usingCDict()`, `ZSTD_loadCEntropy()`.
- Streaming APIs visible here: `ZSTD_createCStream()`, `ZSTD_freeCStream()`, `ZSTD_resetCStream()`, `ZSTD_initCStream*()`.
- Important internal structures/enums: `struct ZSTD_CDict_s`, `ZSTD_compResetPolicy_e`, `ZSTD_indexResetPolicy_e`, `ZSTD_resetTarget_e`, `ZSTD_symbolEncodingTypeStats_t`, `seqStoreSplits`.
- Tunables/limits: `ZSTD_HASHLOG3_MAX`, `ZSTD_INDEXOVERFLOW_MARGIN`, `attachDictSizeCutoffs`, `MIN_SEQUENCES_BLOCK_SPLITTING`, `ZSTD_USE_CDICT_PARAMS_*`.
- This build appears single-threaded in this chunk: `ZSTD_c_nbWorkers`, `ZSTD_c_jobSize`, `ZSTD_c_overlapLog`, and `ZSTD_c_rsyncable` reject nonzero values as “not compiled with multithreading”.

**Dependencies**
- Common infrastructure: allocation wrappers, `zstd_deps.h`, endian/memory helpers, error macros, bit helpers.
- Entropy codecs: FSE and HUF, including static-linking-only FSE symbols.
- Compressor backends: fast, double-fast, lazy, optimal, LDM, sequence/literal compression, superblock compression, pre-split logic.
- Workspace allocator: `ZSTD_cwksp` is used heavily for table/object/buffer allocation, static allocation, dirty/clean table tracking, and size estimation.
- Hash/window helpers and XXH checksum state are used for match indexing, overflow correction, frame checksums, and dictionary windows.

**Integration Role**
- Public compression APIs funnel through `ZSTD_compressBegin_internal()`, `ZSTD_compressContinue_internal()`, and `ZSTD_writeEpilogue()`.
- `ZSTD_resetCCtx_internal()` is the central workspace and state reset path. It resolves final params, sizes buffers/tables, allocates match state, sequence store, LDM state, external sequence buffer, input/output streaming buffers, and entropy state.
- `ZSTD_buildSeqStore()` selects one of several sequence producers: external LDM sequences, generated LDM sequences, external sequence producer callback, or the internal block compressor selected by `ZSTD_selectBlockCompressor()`.
- `ZSTD_compress_frameChunk()` splits input into blocks, enforces window distance, handles overflow correction, chooses target block size / block splitter / normal block path, and writes per-block output.
- Dictionary integration has two paths: attach a CDict match state in-place for small/unknown inputs, or copy CDict tables into the working context for larger inputs.
- CDicts digest dictionaries into prebuilt entropy and match tables, optionally by reference or by copy, with special support for dedicated dictionary search and row match finder decisions.

**Risks And Edge Cases**
- Static contexts cannot resize or internally copy dictionaries; several paths explicitly reject static allocation when growth or ownership is required.
- Pledged source size is tracked as `pledgedSrcSizePlusOne`; mismatches are checked during continue/end paths. Several legacy APIs treat `0` as unknown, while comments say this is transitional.
- Row match finder mode is auto-resolved based on strategy/window size and Linux-kernel-specific SIMD assumptions; using explicit enable can override the auto disable.
- Dictionary lifetime matters: by-reference dictionaries and prefixes are not copied and must outlive compression.
- CDict table copying must remove short-cache tags for `ZSTD_fast`/`ZSTD_dfast`; mishandling this would corrupt match indices.
- Repcode history is subtle around raw/RLE blocks and block splitting. `ZSTD_seqStore_resolveOffCodes()` maintains separate compression/decompression repcode histories to avoid invalid repeated offsets.
- External sequence producer output is validated only by size, non-empty behavior, delimiter insertion, and total implied length; invalid parses can still surface as `externalSequences_invalid` or fallback depending on params.
- Entropy encoding has compatibility workarounds for older zstd decoders, including avoiding tiny final FSE count/bitstream combinations and avoiding first-block RLE in some cases.
- Workspace size estimation and actual reservation must stay in sync; many paths assert estimated space bounds after allocation.
- The chunk ends mid-`ZSTD_initCStream()`, so later streaming code, flush/end APIs, and compression-level tables are not visible here.

**Study Notes**
- Read this file as a state machine: created/init/ongoing/ending stages gate most public operations.
- The most important control flow is: params resolved -> context reset -> dictionary loaded/attached/copied -> sequence store built -> entropy compressed -> block/frame header written -> epilogue/checksum.
- `ZSTD_CCtx_params` contains requested/final behavior; `appliedParams` is the resolved copy used for actual compression.
- Block compression is intentionally layered: match finder creates sequences, entropy layer compresses literals and sequence codes, outer frame layer decides raw/RLE/compressed block representation.
- Dictionary code is performance-sensitive and correctness-sensitive because it shares or copies internal match tables and entropy state across contexts.
- ABI-visible functions include many deprecated wrappers that intentionally just call newer/internal implementations; preserving wrapper behavior matters for compatibility.

### Chunk 2: `chunk-bd5876f0d068-00002-of-00002`

## `sources/bpf-next/lib/zstd/compress/zstd_compress.c`

This chunk covers the streaming compression path, external sequence compression APIs, sequence conversion helpers, stream finalization, and compression parameter lookup for the in-tree Zstd compressor.

**Purpose and integration role**

The visible code is central to Zstd compression execution. It drives `ZSTD_compressStream2()` and related wrappers, manages buffered vs stable input/output modes, emits compressed blocks from externally supplied sequences, finalizes streams, and selects compression parameters from predefined level tables. It integrates with lower-level block/frame machinery such as `ZSTD_compressBegin_internal()`, `ZSTD_compressContinue_public()`, `ZSTD_compressEnd_public()`, `ZSTD_writeFrameHeader()`, entropy compression, block header writing, repcode state, checksum state, and sequence storage.

**Important symbols**

- `ZSTD_compressStream_generic()` is the main streaming state machine over `zcss_init`, `zcss_load`, and `zcss_flush`.
- `ZSTD_compressStream2()` is the public streaming core. It performs validation, transparent initialization, buffer stability checks, compression, and returns pending flush bytes.
- `ZSTD_compressStream()`, `ZSTD_flushStream()`, `ZSTD_endStream()`, and `ZSTD_compress2()` are wrappers around the stream core.
- `ZSTD_CCtx_init_compressStream2()` initializes a compression context for streaming or one-shot compression, resolves parameters, initializes dictionaries, sets block/input/output state, and calls `ZSTD_compressBegin_internal()`.
- `ZSTD_setBufferExpectations()` and `ZSTD_checkBufferStability()` enforce advanced stable-buffer contracts.
- `ZSTD_transferSequences_wBlockDelim()` and `ZSTD_transferSequences_noDelim()` convert public `ZSTD_Sequence` input into internal sequence store entries, with different handling for explicit block delimiters vs implicit block sizing.
- `ZSTD_compressSequences()` compresses a full frame from source bytes plus external sequences.
- `ZSTD_compressSequencesAndLiterals()` compresses from external sequences plus a literal buffer, without the original source.
- `ZSTD_convertBlockSequences()` converts one explicitly delimited block of public sequences into internal `SeqDef` entries.
- `convertSequences_noRepcodes()` has scalar and AVX2 implementations for fast conversion when repcode resolution is disabled.
- `ZSTD_get1BlockSummary()` summarizes a delimiter-terminated sequence block, with AVX2 and scalar variants.
- `ZSTD_getCParams_internal()`, `ZSTD_getCParams()`, `ZSTD_getParams_internal()`, and `ZSTD_getParams()` map compression levels and size hints to compression parameters.
- `ZSTD_registerSequenceProducer()` and `ZSTD_CCtxParams_registerSequenceProducer()` attach or clear an external sequence producer callback.

**Dependencies visible in the chunk**

The code depends heavily on Zstd internal types and helpers: `ZSTD_CCtx`, `ZSTD_CStream`, `ZSTD_outBuffer`, `ZSTD_inBuffer`, `ZSTD_Sequence`, `ZSTD_SequencePosition`, `SeqDef`, `Repcodes_t`, `BlockSummary`, `ZSTD_CCtx_params`, `ZSTD_prefixDict`, and compression/frame parameter structs.

Important helper dependencies include error macros such as `RETURN_ERROR_IF`, `RETURN_ERROR`, `FORWARD_IF_ERROR`, memory helpers such as `ZSTD_memcpy`, `ZSTD_memset`, endian writers `MEM_writeLE24` and `MEM_writeLE32`, block writers `ZSTD_noCompressBlock()` and `ZSTD_rleCompressBlock()`, entropy compressors, repcode helpers, checksum functions `xxh64_update()` and `xxh64_digest()`, and the predefined compression level table from `clevels.h`.

The AVX2 sections depend on `<immintrin.h>`, `__m256i`, `_mm256_*` intrinsics, layout assertions, and exact struct field offsets.

**Behavior and configuration**

Streaming compression supports `ZSTD_e_continue`, `ZSTD_e_flush`, and `ZSTD_e_end`. It has special paths for buffered input/output and stable input/output. Stable input can defer initialization until enough data arrives or a flush/end directive forces initialization, preserving source pointer and position expectations across calls.

`ZSTD_compress2()` temporarily enables stable input and output buffer modes to perform one-shot compression through the stream API, then restores the original requested modes.

External sequence compression supports two sequence formats: explicit block delimiters and no block delimiters. Explicit mode requires delimiter sequences where `offset == 0` and `matchLength == 0`. The literals-only variant requires explicit delimiters, disallows sequence validation, and disallows frame checksum.

Compression level selection clamps or maps levels, including negative levels as fast-mode acceleration via `targetLength`. Dictionary size and source size influence parameter row selection. Dedicated dictionary search adjusts `hashLog` for certain strategies and has a corresponding revert helper.

**Risks and edge cases**

Stable-buffer mode is contract-sensitive. The code validates source pointer, input position, and output remaining size across calls. Callers violating those expectations get `stabilityCondition_notRespected`.

Several paths depend on exact size accounting: input positions, `stableIn_notConsumed`, block size, sequence lengths, literal consumption, and remaining decompressed size. Mismatches return external sequence errors.

External sequence APIs are high risk because invalid offsets, missing delimiters, block sizes larger than remaining source, too many sequences, too-short matches, or literal-size discrepancies can corrupt compression semantics if not caught. This chunk includes validation hooks, but `ZSTD_compressSequencesAndLiterals()` explicitly rejects `validateSequences`.

The no-delimiter sequence copier can split matches or back up the block boundary to avoid producing invalid short matches. This logic is subtle and depends on `minMatch`, `posInSequence`, and `bytesAdjustment`.

The AVX2 conversion path relies on ABI/layout assumptions: `sizeof(ZSTD_Sequence) == 16`, field offsets, `sizeof(SeqDef) == 8`, and little-endian-style byte shuffling assumptions. Any struct layout change would break it, hence the static assertions.

`ZSTD_compressSequencesAndLiterals()` cannot emit uncompressed blocks because it lacks the original source. If entropy compression fails to produce a compressed block, it returns `cannotProduce_uncompressedBlock`.

There is a notable inconsistency in the empty-frame handling: one path checks `dstCapacity < 4` before writing a 3-byte block header with `MEM_writeLE32()`, while the later literals path checks `<3` and uses `MEM_writeLE24()`. In this partial view, this looks intentional or historical but is worth studying because it touches binary output writing.

**Study notes**

Follow the stream lifecycle through `ZSTD_compressStream2()` first: validation, transparent initialization, stability check, generic compression, expectation update, and remaining flush calculation. Then inspect `ZSTD_compressStream_generic()` as the actual state machine.

For external sequences, study the delimiter format and repcode update rules before the entropy compressor call. The distinction between raw offsets, offBase values, and repcodes is central to correctness.

For performance-sensitive work, review the AVX2 blocks carefully. They are not generic vector code; they encode public-to-internal sequence conversion based on exact memory layout.

For parameter behavior, start at `ZSTD_getCParams_internal()`: compression level, size hint, dictionary mode, and adjustment helpers determine the actual `cParams` used by the rest of compression.
