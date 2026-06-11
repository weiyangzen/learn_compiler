## `sources/mold/third-party/zstd/lib/common/zstd_common.c`
Purpose: tiny public-facing bridge for zstd version reporting and error handling. It exposes stable API symbols that wrap internal error machinery.

Important symbols/configuration:
- `ZSTD_versionNumber()`, `ZSTD_versionString()` return compile-time constants from included headers.
- `ZSTD_isError()`, `ZSTD_getErrorName()`, `ZSTD_getErrorCode()`, `ZSTD_getErrorString()` forward to `ERR_*`.
- `#undef ZSTD_isError` matters because `zstd_internal.h` maps it to an inline/internal alias; this file reinstates an exported symbol for external callers.
- `ZSTD_DEPS_NEED_MALLOC` is defined before includes, so dependency plumbing may expose malloc-related shims even though this file itself only wraps APIs.

Dependencies:
- `error_private.h` for `ERR_*`.
- `zstd_internal.h` for version macros/types and the prior `ZSTD_isError` macro definition.

Integration role:
- Sits at the ABI boundary for common utility functions shared by the embedded zstd copy inside `mold`.
- Keeps public API stable while letting internals use macro/inlined error checks.

Risks:
- Minimal logic here; main risk is ABI mismatch if headers and compiled objects disagree on version/error enum definitions.
- Macro/export duality around `ZSTD_isError` is easy to miss during refactors.

Study notes:
- Treat this as the canonical example of zstd’s pattern: internal macros for performance, separate C TU for exported symbols.
- If tracing public API exposure, this file is one of the entry points to inspect first.

## `sources/mold/third-party/zstd/lib/common/zstd_deps.h`
Purpose: portability layer that centralizes libc/compiler dependencies so zstd can be retargeted to reduced-libc or custom environments.

Important symbols/configuration:
- Base dependency macros: `ZSTD_memcpy`, `ZSTD_memmove`, `ZSTD_memset`, with GCC builtins preferred.
- Feature-gated sections controlled by `ZSTD_DEPS_NEED_*`:
  - `MALLOC`: `ZSTD_malloc`, `ZSTD_calloc`, `ZSTD_free`
  - `MATH64`: `ZSTD_div64`
  - `ASSERT`: `assert()`
  - `IO`: `ZSTD_DEBUG_PRINT`
  - `STDINT`: `intptr_t` support
- `_GNU_SOURCE` is conditionally forced on Linux-like targets before standard headers, specifically to preserve downstream availability of `qsort_r()` when sources are combined.

Dependencies:
- Standard headers only: `limits.h`, `stddef.h`, `string.h`, plus optional `stdlib.h`, `assert.h`, `stdio.h`, `stdint.h`.

Integration role:
- Shared low-level contract used across common/compress code.
- Lets the third-party zstd copy compile in different environments without touching algorithmic code.

Risks:
- `_GNU_SOURCE` alters libc feature exposure globally in amalgamated builds; that can subtly affect unrelated code in a unified TU.
- Builtin-vs-libc selection may affect sanitizer visibility or unusual toolchains.
- Consumers replacing this header must preserve semantics, alignment expectations, and side effects.

Study notes:
- This file is infrastructure, not algorithmic logic, but it strongly shapes portability and build behavior.
- The `ZSTD_DEPS_NEED_*` pattern is worth following upward when analyzing why a TU includes specific libc features.

## `sources/mold/third-party/zstd/lib/common/zstd_internal.h`
Purpose: central internal header shared across compression, decompression, and dictionary-building paths. It defines format constants, coding tables, hot inline copy helpers, and key internal declarations.

Important symbols/configuration:
- Pulls in most of zstd’s internal substrate: `compiler.h`, `cpu.h`, `mem.h`, `debug.h`, `error_private.h`, `../zstd.h`, `fse.h`, `huf.h`, `xxhash.h`, optional `zstd_trace.h`.
- Public/static-linking config toggles: `ZSTD_STATIC_LINKING_ONLY`, `FSE_STATIC_LINKING_ONLY`, `XXH_STATIC_LINKING_ONLY`.
- Shared format constants:
  - block/frame sizes, `ZSTD_REP_NUM`, `repStartValue`
  - entropy coding parameters such as `MaxML`, `MaxLL`, `MaxOff`, `MLFSELog`, `LLFSELog`, `OffFSELog`
  - default normalization tables `LL_defaultNorm`, `ML_defaultNorm`, `OF_defaultNorm`
- Hot inline memory helpers:
  - `ZSTD_copy8`, `ZSTD_copy16`
  - `ZSTD_wildcopy()` with explicit overlap mode contract
  - `ZSTD_limitCopy()`
- Workspace heuristics:
  - `ZSTD_WORKSPACETOOLARGE_FACTOR`
  - `ZSTD_WORKSPACETOOLARGE_MAXDURATION`
- Internal types/APIs:
  - `ZSTD_bufferMode_e`
  - `ZSTD_frameSizeInfo`
  - `blockProperties_t`
  - declarations for `ZSTD_invalidateRepCodes`, `ZSTD_getcBlockSize`, `ZSTD_decodeSeqHeaders`
  - `ZSTD_cpuSupportsBmi2()` runtime feature probe

Dependencies:
- Extensive reliance on architecture/compiler feature macros from included headers.
- SIMD branches for ARM NEON and x86 SSE2 in copy helpers.
- Error handling aliases `ZSTD_isError`, `FSE_isError`, `HUF_isError` map to `ERR_isError`.

Integration role:
- This is the main internal contract layer tying format definitions to both encoder and decoder implementations.
- Copy helpers and coding-table constants are performance-critical primitives used across the library.
- Runtime BMI2 detection supports dispatch decisions in compression code.

Risks:
- `ZSTD_wildcopy()` intentionally over-reads/writes up to `WILDCOPY_OVERLENGTH`; callers must satisfy buffer slack guarantees.
- Overlap rules are subtle; misuse can yield silent corruption.
- Many constants are protocol-sensitive; changing them breaks compatibility or invalidates compression tables.
- Arch-specific copy paths require correct include/macro environment.

Study notes:
- When learning zstd internals, this header is the map of shared invariants.
- Pay special attention to the copy helpers and normalization tables; they underpin both performance and bitstream structure.
- The comments around overlap and literal-buffer placement explain real decoder safety constraints.

## `sources/mold/third-party/zstd/lib/common/zstd_trace.h`
Purpose: optional tracing ABI for observing compression/decompression calls without hard-linking tracing code into every build.

Important symbols/configuration:
- Weak-symbol detection via `ZSTD_HAVE_WEAK_SYMBOLS`, enabled only on conservative GNUC+ELF architectures and explicitly disabled on Apple/Windows/Cygwin/AIX.
- `ZSTD_TRACE` defaults to `ZSTD_HAVE_WEAK_SYMBOLS` unless overridden.
- `ZSTD_WEAK_ATTR` decorates trace hooks.
- Trace payload:
  - `ZSTD_Trace` with version, streaming flag, dictionary metadata, sizes, resolved params, and context pointers.
  - `ZSTD_TraceCtx` opaque nonzero token returned by begin hooks.
- Hooks:
  - `ZSTD_trace_compress_begin/end`
  - `ZSTD_trace_decompress_begin/end`

Dependencies:
- Only `<stddef.h>` directly, plus forward declarations of `ZSTD_CCtx_s`, `ZSTD_DCtx_s`, `ZSTD_CCtx_params_s`.

Integration role:
- Enables out-of-line observability with minimal overhead when unsupported.
- `zstd_internal.h` conditionally includes it and otherwise sets `ZSTD_TRACE` to `0`, so core code can compile against a uniform switch.

Risks:
- ABI stability is intentionally version-gated only by the first `version` field; consumers must verify before interpreting later fields.
- Weak-symbol behavior is platform/toolchain-sensitive.
- Pointer-bearing trace structs are useful for correlation but can expose implementation details to instrumentation.

Study notes:
- This is an observability seam, not core compression logic.
- The design goal is “optional hooks with no hard dependency”; weak symbols are the key mechanism to understand.

## `sources/mold/third-party/zstd/lib/compress/clevels.h`
Purpose: static lookup table of predefined compression parameters for zstd compression levels across source-size buckets.

Important symbols/configuration:
- `ZSTD_MAX_CLEVEL 22`
- `ZSTD_defaultCParameters[4][ZSTD_MAX_CLEVEL+1]`
  - 4 source-size regimes:
    - default: `> 256 KB`
    - `<= 256 KB`
    - `<= 128 KB`
    - `<= 16 KB`
- Each entry is a `ZSTD_compressionParameters` tuple, annotated in comments as `W, C, H, S, L, TL, strat`.
- Strategies range from `ZSTD_fast` through `ZSTD_btultra2`.
- Index 0 in each row is the “base for negative levels”.

Dependencies:
- `../zstd.h` with `ZSTD_STATIC_LINKING_ONLY` to expose `ZSTD_compressionParameters`.

Integration role:
- Encodes zstd’s default compression-level policy without runtime tuning logic.
- Likely consumed by higher-level parameter selection code to map user-facing levels to algorithmic knobs.

Risks:
- This table is highly behavior-defining: small changes can materially alter speed, memory, and ratio.
- Source-size bucket boundaries are embedded policy; callers must choose the correct row elsewhere.
- Static header definition means every includer gets its own copy unless optimized away.

Study notes:
- This is policy data, not algorithm implementation.
- Good place to study how zstd escalates from fast/hash-chain modes to binary-tree optimal parsing at higher levels.

## `sources/mold/third-party/zstd/lib/compress/fse_compress.c`
Purpose: Finite State Entropy encoder-side implementation, covering CTable construction, normalized count serialization, count normalization, and bitstream encoding using a prebuilt table.

Important symbols/configuration:
- Template-oriented compile contract:
  - requires `FSE_FUNCTION_EXTENSION` and `FSE_FUNCTION_TYPE`
  - uses `FSE_FUNCTION_NAME`/`FSE_TYPE_NAME` concatenation macros
- Core builders:
  - `FSE_buildCTable_wksp()`
  - `FSE_buildCTable_rle()`
- Header/stat encoding:
  - `FSE_NCountWriteBound()`
  - `FSE_writeNCount_generic()`
  - `FSE_writeNCount()`
- Table-log selection/normalization:
  - `FSE_minTableLog()`
  - `FSE_optimalTableLog_internal()`, `FSE_optimalTableLog()`
  - `FSE_normalizeM2()`
  - `FSE_normalizeCount()`
- Data encoding:
  - `FSE_compress_usingCTable_generic()`
  - `FSE_compress_usingCTable()`
  - `FSE_compressBound()`
- Dependency toggles request malloc and 64-bit math from `zstd_deps.h`.

Dependencies:
- Histogram source counts via `hist.h`.
- Bitstream writer via `bitstream.h`.
- Core FSE types/constants via `fse.h`.
- Error handling via `error_private.h`.
- `bits.h` for `ZSTD_highbit32`.
- `mem.h` helpers like `MEM_write64`.

Integration role:
- This is the encoder half of zstd’s entropy backend for FSE-coded metadata/streams.
- Used directly for FSE blocks and indirectly by Huffman weight compression in `huf_compress.c`.
- Workspace APIs reduce stack pressure and permit external memory management.

Risks:
- Many routines rely on strict table/workspace sizing and alignment; failures return encoded error values, not C exceptions.
- `FSE_buildCTable_wksp()` contains performance-specialized symbol spreading, including controlled writes past nominal table end into scratch padding; callers must satisfy layout assumptions.
- `FSE_normalizeCount()` has corner-case fallback logic (`FSE_normalizeM2`) that is easy to break if altered.
- Compression can legitimately return `0` to mean “not compressible / not enough room”, which callers must distinguish from error-coded `size_t`.

Study notes:
- Learn the pipeline in order: histogram -> normalize -> write NCount -> build CTable -> encode symbols.
- The table-spread logic is central to FSE; the comments link it to the underlying distribution method.
- Watch the distinction between true errors (`ERROR(...)`) and “no compression benefit” returns.

## `sources/mold/third-party/zstd/lib/compress/hist.c`
Purpose: histogram/counting primitives for byte-frequency analysis, with simple and workspace-accelerated implementations.

Important symbols/configuration:
- Public entry points:
  - `HIST_isError()`
  - `HIST_add()`
  - `HIST_count_simple()`
  - `HIST_countFast_wksp()`
  - `HIST_count_wksp()`
  - optional wrappers `HIST_countFast()` / `HIST_count()` when unused functions are enabled
- Internal engine:
  - `HIST_count_parallel_wksp()` uses four 256-entry intermediate tables.
- Heuristics:
  - source sizes `< 1500` use the simple counter.
- Input-check mode enum:
  - `trustInput`
  - `checkMaxSymbolValue`

Dependencies:
- `mem.h` for `BYTE`, `MEM_read32`, `ZSTD_memmove`
- `debug.h` for assertions/logging
- `error_private.h` for `ERROR`
- `hist.h` for declarations and workspace constants

Integration role:
- Feeds entropy encoders with symbol frequencies.
- Shared by both FSE and HUF compression paths.
- Workspace versions avoid large stack allocations and improve throughput on larger inputs.

Risks:
- “Fast” variants assume input bytes do not exceed `*maxSymbolValuePtr`; violating that contract can segfault or corrupt memory.
- Workspace must be 4-byte aligned and sufficiently large.
- `HIST_count_parallel_wksp()` assumes byte alphabet and fixed 256-sized temporary counters.

Study notes:
- This file is performance plumbing: same logical result, different counting strategies.
- The striped four-counter approach is specifically about better OoO CPU utilization under repeated-byte distributions.

## `sources/mold/third-party/zstd/lib/compress/hist.h`
Purpose: public/internal header declaring histogram APIs and workspace requirements.

Important symbols/configuration:
- API declarations:
  - `HIST_count()`
  - `HIST_isError()`
  - `HIST_count_wksp()`
  - `HIST_countFast()`
  - `HIST_countFast_wksp()`
  - `HIST_count_simple()`
  - `HIST_add()`
- Workspace constants:
  - `HIST_WKSP_SIZE_U32 1024`
  - `HIST_WKSP_SIZE` in bytes
- Includes `../common/zstd_deps.h` for `size_t`.

Dependencies:
- Only `zstd_deps.h` directly; implementation details live in `hist.c`.

Integration role:
- Defines the contract other compression modules consume when collecting frequency stats.
- Documents which variants are safe vs unsafe and the required workspace sizing.

Risks:
- Safety caveats are API-level, not enforced by the type system.
- The header’s comments are important for correct use of the “Fast” and `_wksp` variants.

Study notes:
- Useful as the concise contract summary before reading `hist.c`.
- Note that “unsafe” here specifically means out-of-range byte values relative to the caller-provided symbol bound.

## `sources/mold/third-party/zstd/lib/compress/huf_compress.c`
Purpose: Huffman encoder implementation for zstd, including table construction/serialization, compressed-size estimation, and 1-stream / 4-stream Huffman bitstream generation with workspace-aware APIs.

Important symbols/configuration:
- Core node/table types:
  - `nodeElt`
  - `rankPos`
  - `huffNodeTable`
  - workspace structs `HUF_CompressWeightsWksp`, `HUF_WriteCTableWksp`, `HUF_buildCTable_wksp_tables`, `HUF_compress_tables_t`
- Workspace handling:
  - `HUF_WORKSPACE_MAX_ALIGNMENT`
  - `HUF_alignUpWorkspace()`
- Huffman table serialization:
  - `HUF_compressWeights()` compresses weight lists via FSE
  - `HUF_readCTableHeader()`, `HUF_writeCTableHeader()`
  - `HUF_writeCTable_wksp()`
  - `HUF_readCTable()`
  - `HUF_getNbBitsFromCTable()`
- Tree construction and validation:
  - `HUF_sort()`, bucket strategy via `HUF_getIndex()`
  - `HUF_buildTree()`
  - `HUF_setMaxHeight()` enforces max code length while preserving canonical validity
  - `HUF_buildCTableFromTree()`
  - `HUF_buildCTable_wksp()`
  - `HUF_estimateCompressedSize()`
  - `HUF_validateCTable()`
- Bitstream writer:
  - custom `HUF_CStream_t`
  - `HUF_initCStream()`, `HUF_addBits()`, `HUF_flushBits()`, `HUF_closeCStream()`
  - `HUF_compress1X_usingCTable_internal_body_loop()` with aggressive unrolling
- Compression entry points:
  - `HUF_compress1X_usingCTable()`
  - `HUF_compress4X_usingCTable()`
  - `HUF_compress1X_repeat()`
  - `HUF_compress4X_repeat()`
- CPU/dispatch tuning:
  - dynamic BMI2 specialization under `DYNAMIC_BMI2`
  - `HUF_flags_*` influence optimal depth, repeat-table preference, suspected incompressibility checks
- Heuristics:
  - incompressibility sampling constants `SUSPECT_INCOMPRESSIBLE_SAMPLE_SIZE` and `_RATIO`
  - 4-stream compression uses a 6-byte jump table for first three segment sizes

Dependencies:
- `zstd_deps.h`, `compiler.h`, `bitstream.h`
- `hist.h` for frequency counts
- `fse.h` for weight/header compression
- `huf.h` for public Huffman types/constants
- `error_private.h`, `bits.h`
- Architecture helpers via `MEM_32bits()` and endian write helpers

Integration role:
- Implements zstd’s Huffman literal compression path.
- Reuses FSE internally to compress Huffman table weights, so this file sits at the intersection of both entropy coders.
- Repeat-table support makes it stateful across blocks for better compression/speed tradeoffs.

Risks:
- Heavy reliance on workspace size/alignment and exact table layout.
- Many functions return `0` for “not compressible” or “insufficient room”, while true failures use error-coded `size_t`; callers must branch carefully.
- `HUF_setMaxHeight()` is subtle canonical-tree repair logic; modifications risk invalid tables or worse compression.
- Stream-writing fast paths assume tight bounds (`HUF_tightCompressBound`) and table-log-specific unroll safety.
- Repeat-table reuse can regress correctness if `HUF_validateCTable()` checks are bypassed.

Study notes:
- This file is best understood in phases: histogram -> sort/build tree -> cap height -> serialize table -> encode stream.
- The custom `HUF_CStream_t` differs materially from generic `BIT_CStream_t`; the comments explain the reversed/top-bit packing model.
- The 1X vs 4X split is a major integration point: same CTable, different framing and throughput tradeoff.
- If tracing compression decisions, `HUF_compress_internal()` is the main orchestrator and best entry point.
