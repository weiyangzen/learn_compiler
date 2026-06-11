## `sources/mold/third-party/zstd/lib/decompress/zstd_decompress.c`
- Purpose: main Zstandard frame/decompression entrypoint. It owns `ZSTD_DCtx` lifecycle, frame/skippable-frame parsing, dictionary selection/loading, one-shot decompression (`ZSTD_decompress*`), and streaming state machine (`ZSTD_decompressStream`, `ZSTD_decompressContinue`).
- Important configuration/macros: `ZSTD_HEAPMODE` chooses heap vs stack context in `ZSTD_decompress()`. `ZSTD_LEGACY_SUPPORT` gates old-format decoding paths. `ZSTD_MAXWINDOWSIZE_DEFAULT` sets default accepted frame window. `ZSTD_NO_FORWARD_PROGRESS_MAX` bounds stalled streaming loops.
- Important symbols: DDict hashset helpers (`ZSTD_DDictHashSet_*`) implement multi-dictionary lookup by frame `dictID`; context init/reset/free functions (`ZSTD_initDCtx_internal`, `ZSTD_DCtx_reset`, `ZSTD_freeDCtx`); header and size helpers (`ZSTD_getFrameHeader_advanced`, `ZSTD_findFrameSizeInfo`, `ZSTD_decompressBound`, `ZSTD_decompressionMargin`); dictionary APIs (`ZSTD_DCtx_loadDictionary_*`, `ZSTD_DCtx_refDDict`, `ZSTD_DCtx_setParameter`).
- Dependencies/integration: depends on common memory/error/bit utilities, XXH64 for checksum, FSE/HUF tables, `zstd_ddict.h` for digested dictionaries, and delegates compressed block payload decoding to `ZSTD_decompressBlock_internal()` in `zstd_decompress_block.c`. Public APIs here orchestrate the lower-level block decoder and expose compatibility wrappers (`ZSTD_DStream`, deprecated-style init/reset behavior).
- Risks/edge cases: many size/overflow checks protect frame/block/header math, but correctness depends on careful stage transitions and continuity tracking. Multi-DDict mode mutates referenced dictionary choice from frame headers and is unsupported for static contexts. Streaming has subtle hostage-byte / no-forward-progress logic, stable-output-buffer enforcement, and different behavior for raw blocks vs compressed blocks.
- Study notes: trace the flow `ZSTD_decompressStream()` -> `zdss_loadHeader/read/load/flush` -> `ZSTD_decompressContinue()` -> `ZSTD_decompressBlock_internal()`. Also note two parallel notions of state: `streamStage` for buffered stream API and `stage`/`expected` for bufferless block-by-block streaming.

## `sources/mold/third-party/zstd/lib/decompress/zstd_decompress_block.c`
- Purpose: decodes compressed blocks after frame/block headers are already validated. It handles literals decoding, FSE table reconstruction, sequence decoding, match/literal execution, overlap-safe copies, and decoder variant dispatch.
- Important symbols: `ZSTD_getcBlockSize()` parses 3-byte block headers; `ZSTD_decodeLiteralsBlock()` parses literal encodings (`set_basic`, `set_rle`, `set_compressed`, `set_repeat`); `ZSTD_buildFSETable()` / `ZSTD_buildSeqTable()` reconstruct sequence decode tables; `ZSTD_decodeSequence()` decodes one `(litLen, matchLen, offset)` triple; `ZSTD_execSequence*()` materialize matches/literals into output; `ZSTD_decompressBlock_internal()` ties the whole block pipeline together.
- Performance/CPU specialization: has runtime BMI2 dispatch (`DYNAMIC_BMI2`), short vs long sequence decoders, explicit prefetch-based long-offset path, alignment asm for x86_64 hot loops, and careful `wildcopy`/overlap helpers. This file is highly micro-optimized and ABI-sensitive in its assumptions about table layouts and buffer slack.
- Dependencies/integration: consumes `ZSTD_DCtx` fields defined in `zstd_decompress_internal.h` (entropy tables, repcodes, prefix/extdict pointers, literal buffers). Uses FSE/HUF/bitstream helpers from common headers and is invoked from both one-shot and streaming paths in `zstd_decompress.c`.
- Risks/edge cases: correctness relies on exact bounds around split literal buffers, extDict/prefix transitions, long-offset decoding on 32-bit, and wildcopy overread allowances. Many helpers intentionally permit limited overread/overwrite within reserved slack; misuse outside documented invariants would be dangerous. Offset/repcodes logic is subtle, especially repeat-offset handling when `litLength == 0`.
- Study notes: understand the block phases in order: literals -> sequence headers/tables -> sequence loop -> last literals. For behavior, compare `ZSTD_execSequence()` vs `ZSTD_execSequenceEnd()` and the split-literal variants; for performance, inspect the dispatch in `ZSTD_decompressBlock_internal()` that chooses prefetch vs standard decoders.

## `sources/mold/third-party/zstd/lib/decompress/zstd_decompress_block.h`
- Purpose: internal header for compressed-block decompression. It exposes the block decoder and FSE-table builder to the rest of the decompressor while keeping these APIs out of the public surface.
- Important symbols: `streaming_operation` tells block code whether output/literal placement must respect streaming constraints; `ZSTD_decompressBlock_internal()` is the core internal block decoder; `ZSTD_buildFSETable()` exposes table construction; `ZSTD_decompressBlock_deprecated()` preserves an internal name that avoids deprecated-public-API warnings.
- Dependencies/integration: includes public `zstd.h`, internal `zstd_internal.h`, and `zstd_decompress_internal.h`; it is the bridge between frame-level logic in `zstd_decompress.c` and block-level implementation in `zstd_decompress_block.c`.
- Risks: comments explicitly state `ZSTD_buildFSETable()` cannot validate inputs and must only be called with prevalidated parameters and properly aligned workspace. This header is small, but it codifies invariants relied on by optimized implementation code.
- Study notes: useful as the minimal API map for decompression internals; if tracing call relationships, start here and then read the corresponding implementations.

## `sources/mold/third-party/zstd/lib/decompress/zstd_decompress_internal.h`
- Purpose: shared internal definitions for decompression modules. It defines decode tables, workspace sizes, stream/block stage enums, dictionary bookkeeping, literal buffer modes, and the full `ZSTD_DCtx_s` layout.
- Important symbols/configuration: base tables `LL_base`, `OF_base`, `OF_bits`, `ML_base`; `ZSTD_seqSymbol` and `ZSTD_seqSymbol_header`; workspace sizing macros like `ZSTD_BUILD_FSE_TABLE_WKSP_SIZE`; stream stages `ZSTD_dStage` and `ZSTD_dStreamStage`; dictionary modes `ZSTD_dictUses_e`; literal placement enum `ZSTD_litLocation_e`.
- `ZSTD_DCtx_s` role: central decompression state object carrying entropy tables, bitstream/output continuity info, frame params, checksum state, dictionary references (`ddict`, `ddictLocal`, `ddictSet`), buffered streaming buffers, literal scratch buffers, legacy support fields, and tracing/fuzzing hooks.
- Dependencies/integration: included by both decompression C files; imports constants and types from common headers and public zstd headers. The layout and sizing here directly constrain performance code in block decoding and lifecycle/reset code in frame decompression.
- Risks: this header embeds many low-level invariants: workspace aliasing expectations, extra literal slack for wildcopy, buffer sizes for HUF/FSE construction, and context fields that must stay synchronized across multiple state machines. Changes here are high-risk for memory layout, performance, and ABI compatibility inside the vendored zstd code.
- Study notes: treat this as the decompressor’s data model. Understanding `previousDstEnd`/`prefixStart`/`virtualStart`/`dictEnd`, plus `stage` vs `streamStage`, is essential before reading the .c files.

## `sources/mold/third-party/zstd/lib/deprecated/zbuff.h`
- Purpose: deprecated buffered streaming API compatibility header. It remaps old `ZBUFF_*` names onto `ZSTD_CStream`/`ZSTD_DStream` and documents legacy calling conventions.
- Important symbols/configuration: `ZBUFF_DEPRECATED(...)` expands to compiler-specific deprecation attributes unless `ZBUFF_DISABLE_DEPRECATE_WARNINGS` is set. Typedefs `ZBUFF_CCtx` and `ZBUFF_DCtx` alias current stream context types. Declares deprecated init/continue/flush/end/recommended-size/error helpers.
- Integration role: pure compatibility surface for older callers; actual behavior is implemented by thin wrappers in `zbuff_common.c`, `zbuff_compress.c`, and `zbuff_decompress.c`, which forward into current `ZSTD_*` APIs.
- Risks: public comments warn this API is deprecated and should migrate to `zstd.h`. The `ZBUFF_STATIC_LINKING_ONLY` section exposes experimental/static-only advanced constructors and init helpers; using them with dynamic linkage is explicitly discouraged.
- Study notes: useful for identifying legacy ABI commitments. The header is mostly documentation plus symbol aliases; no algorithmic logic lives here.

## `sources/mold/third-party/zstd/lib/deprecated/zbuff_common.c`
- Purpose: deprecated error-wrapper implementation for `ZBUFF_*`.
- Important symbols: `ZBUFF_isError()` forwards to `ERR_isError()`, and `ZBUFF_getErrorName()` forwards to `ERR_getErrorName()`.
- Dependencies/integration: depends on internal error helpers and the deprecated `zbuff.h` declarations. This is a thin compatibility shim, not a distinct subsystem.
- Risks: essentially none in algorithmic terms; its only role is preserving old symbol names and error-reporting behavior.
- Study notes: confirms that deprecated buffered API error semantics are identical to the core zstd error system.

## `sources/mold/third-party/zstd/lib/deprecated/zbuff_compress.c`
- Purpose: deprecated buffered streaming compression wrappers around the modern `ZSTD_CStream` API.
- Important symbols: constructors/destructor (`ZBUFF_createCCtx*`, `ZBUFF_freeCCtx`), init paths (`ZBUFF_compressInit`, `ZBUFF_compressInitDictionary`, `ZBUFF_compressInit_advanced`), streaming entrypoints (`ZBUFF_compressContinue`, `ZBUFF_compressFlush`, `ZBUFF_compressEnd`), and recommended-size wrappers.
- Integration role: translates legacy pointer-and-size-inout calling convention into `ZSTD_inBuffer`/`ZSTD_outBuffer` and forwards to `ZSTD_compressStream`, `ZSTD_flushStream`, `ZSTD_endStream`, or parameterized `ZSTD_CCtx_*` setup.
- Dependencies/configuration: requires `ZBUFF_STATIC_LINKING_ONLY` for advanced declarations, uses `error_private.h` for `FORWARD_IF_ERROR`, and depends on public parameter APIs like `ZSTD_CCtx_setParameter()` and dictionary loading.
- Risks: `ZBUFF_compressInit_advanced()` manually maps older `ZSTD_parameters` fields onto newer parameter setters; this is compatibility glue and could diverge if the modern parameter model changes. Otherwise logic is intentionally thin.
- Study notes: good reference for how older streaming wrappers adapted scalar size pointers to the newer buffer structs.

## `sources/mold/third-party/zstd/lib/deprecated/zbuff_decompress.c`
- Purpose: deprecated buffered streaming decompression wrappers around `ZSTD_DStream`.
- Important symbols: `ZBUFF_createDCtx*`, `ZBUFF_freeDCtx`, `ZBUFF_decompressInit*`, `ZBUFF_decompressContinue`, and recommended-size wrappers.
- Integration role: converts legacy `dst/src + size_t*` interface into `ZSTD_outBuffer` / `ZSTD_inBuffer` and forwards directly to `ZSTD_initDStream*` and `ZSTD_decompressStream`.
- Dependencies/configuration: includes `zstd.h` with `ZSTD_DISABLE_DEPRECATE_WARNINGS` to silence use of deprecated underlying init helpers, then includes `zbuff.h`.
- Risks: minimal wrapper logic; the main maintenance concern is preserving exact legacy semantics for partial consumption and output counts while underlying stream behavior evolves.
- Study notes: pairs with `zbuff_compress.c`; together they show the full deprecated compatibility layer is intentionally thin and delegates all real behavior to the current stream APIs.
