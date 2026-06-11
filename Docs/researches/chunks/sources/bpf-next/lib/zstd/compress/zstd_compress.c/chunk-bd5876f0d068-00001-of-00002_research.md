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
