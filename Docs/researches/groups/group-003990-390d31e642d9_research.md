## `sources/bpf-next/lib/zstd/common/fse.h`
- Purpose: public and static-linking API surface for the Finite State Entropy codec used by zstd. It declares version/error helpers, table builders, normalized-count serialization, streaming encode/decode state types, and many inline primitives.
- Important symbols/configuration: `FSE_PUBLIC_API` controls DLL/export visibility; version macros (`FSE_VERSION_*`, `FSE_VERSION_NUMBER`); static allocation macros like `FSE_CTABLE_SIZE_*`, `FSE_DTABLE_SIZE_*`, `FSE_DECOMPRESS_WKSP_SIZE_*`; tuning constants `FSE_MAX_MEMORY_USAGE`, `FSE_MAX_SYMBOL_VALUE`, `FSE_MAX_TABLELOG`, `FSE_MIN_TABLELOG`; `FSE_repeat` models table reuse state.
- Dependencies: `zstd_deps.h` for `size_t`; `bitstream.h` and `mem.h`-style types/functions in static-linking-only mode; inline code relies on `MEM_read16`, `BIT_*`, `assert`, and fixed-width types/macros defined elsewhere.
- Integration role: central contract between FSE encoder/decoder implementations and higher-level zstd/HUF code. `huf.h` explicitly depends on FSE APIs for header/weight compression. Inline encode/decode helpers are performance-critical ABI-like internals shared across TUs.
- Risks: many macros encode layout assumptions and workspace formulas; mis-sized buffers or bad alignment will corrupt tables. Unsafe path `FSE_decodeSymbolFast()` is only valid when no symbol exceeds 50% probability. Reverse-direction stream semantics are easy to misuse when integrating custom bitstreams.
- Study notes: the file is split into a public API area and a `FSE_STATIC_LINKING_ONLY` internal area. The inline structs `FSE_symbolCompressionTransform`, `FSE_DTableHeader`, and `FSE_decode_t` explain the exact CTable/DTable memory layout used by the `.c` files.

## `sources/bpf-next/lib/zstd/common/fse_decompress.c`
- Purpose: implements FSE decode table construction and block decompression, including workspace-based entrypoints and optional BMI2-specialized dispatch.
- Important symbols/configuration: `FSE_buildDTable_internal()` builds `FSE_DTable` from normalized counts; `FSE_decompress_usingDTable_generic()` runs the dual-state decode loop; `FSE_decompress_wksp_body()` parses the serialized counts via `FSE_readNCount_bmi2()`, allocates the table inside caller workspace, and selects fast vs safe decoding from `FSE_DTableHeader.fastMode`.
- Dependencies: `bitstream.h`, `fse.h`, `error_private.h`, `zstd_deps.h`, `bits.h` (`ZSTD_highbit32`), plus `compiler.h` for force-inline/BMI2 attributes.
- Integration role: this is the concrete implementation behind the decompression-facing APIs declared in `fse.h`. It is also a building block for Huffman metadata decoding because HUF reuses FSE-coded headers elsewhere.
- Risks: workspace sizing/alignment is strict and enforced by macros from `fse.h`; if `cSrcSize` or the serialized normalized counts are wrong, failures surface as corruption or size errors. The hot decode loop relies on static conditions tied to `FSE_MAX_TABLELOG` and bit-container width, so config changes can affect correctness/perf.
- Study notes: there are two symbol spreading paths in `FSE_buildDTable_internal()`; the “no low-prob symbols” path is optimized for branch reduction using an intermediate `spread` buffer and unrolled placement. The decompressor keeps two decode states and emits 4 symbols per main-loop iteration.

## `sources/bpf-next/lib/zstd/common/huf.h`
- Purpose: public/internal header for Huffman coding in zstd, including compression/decompression APIs, flags, workspace sizes, static table allocation macros, and table serialization/deserialization entrypoints.
- Important symbols/configuration: `HUF_BLOCKSIZE_MAX`, `HUF_TABLELOG_MAX`, `HUF_TABLELOG_DEFAULT`, `HUF_SYMBOLVALUE_MAX`; flags enum `HUF_flags_e` controls BMI2 use, optimal depth probing, repeat-table preference, incompressibility sampling, asm disable, and fast-decoder disable; `HUF_repeat` manages table reuse.
- Dependencies: `zstd_deps.h`, `mem.h`, and `fse.h` with `FSE_STATIC_LINKING_ONLY` because HUF table headers/stats are compressed using FSE infrastructure.
- Integration role: the main Huffman contract used by zstd literals compression/decompression. It bridges raw symbol histograms, canonical Huffman tables, FSE-compressed table descriptions, and multiple stream decoder/encoder variants.
- Risks: workspace contracts are large and exact; several APIs require 4-byte alignment. Build-time knobs like `HUF_FORCE_DECOMPRESS_X1/X2` or flag combinations materially change decoder selection and performance. Static table macros encode specific initial header words, so callers must use the right variant.
- Study notes: `HUF_readStats_wksp()` sizes itself from `FSE_DECOMPRESS_WKSP_SIZE_*`, showing that Huffman tree headers are decoded through FSE machinery. `HUF_selectDecoder()` is the public heuristic hook for picking X1 vs X2 decode shapes.

## `sources/bpf-next/lib/zstd/common/mem.h`
- Purpose: Linux-kernel-specific memory portability layer providing basic integer typedefs plus unaligned native/endian-aware loads, stores, and byte swaps.
- Important symbols/configuration: `MEM_STATIC` is `static inline`; typedefs `BYTE`, `U16`, `U32`, `U64`, etc.; helpers such as `MEM_readLE32()`, `MEM_writeLE64()`, `MEM_readBE32()`, `MEM_swapST()`, and platform probes `MEM_32bits()`, `MEM_64bits()`, `MEM_isLittleEndian()`.
- Dependencies: kernel headers `linux/unaligned.h`, `linux/swab.h`, `linux/types.h`, and `debug.h`.
- Integration role: foundational portability primitive for nearly every entropy codec path. FSE/HUF code depends on these helpers for exact table layout, bitstream IO, and endian-safe serialization without direct libc.
- Risks: behavior is intentionally tied to Linux kernel helpers and compile-time endianness macros, so this is not a generic upstream libc implementation. Size-dependent helpers like `MEM_readLEST()` assume `size_t` is either 32 or 64 bits.
- Study notes: unlike upstream-style portability layers that may use `memcpy`, this version leans on kernel unaligned access helpers, which matters for ABI expectations inside the kernel tree.

## `sources/bpf-next/lib/zstd/common/portability_macros.h`
- Purpose: pure-macro portability/configuration header shared by C and assembly code.
- Important symbols/configuration: fallback definitions for `__has_attribute`, `__has_builtin`, `__has_feature`; `ZSTD_HIDE_ASM_FUNCTION()` for ELF/Apple symbol visibility in assembly; `DYNAMIC_BMI2` runtime-dispatch enablement logic; `ZSTD_ASM_SUPPORTED` hardcoded to `1`; `ZSTD_ENABLE_ASM_X86_64_BMI2` hardcoded to `0`; optional CET hook `ZSTD_CET_ENDBRANCH`.
- Dependencies: only preprocessor/compiler environment, plus optional `<cet.h>` inclusion when available.
- Integration role: controls whether BMI2-specialized functions are compiled and whether assembly-specific paths can be referenced. `fse_decompress.c` and `huf_compress.c` rely on `DYNAMIC_BMI2`.
- Risks: comments describe richer detection than the current macro values actually enable; notably `ZSTD_ENABLE_ASM_X86_64_BMI2` is disabled outright here, so assembly paths are effectively suppressed regardless of other conditions. Because this file must stay macro-only, accidental C additions would break assembly inclusion.
- Study notes: the kernel-port version appears deliberately conservative about assembly even while permitting runtime BMI2 dispatch in C.

## `sources/bpf-next/lib/zstd/common/zstd_common.c`
- Purpose: exports the stable zstd version and error-management functions.
- Important symbols/configuration: `ZSTD_versionNumber()`, `ZSTD_versionString()`, `ZSTD_isError()`, `ZSTD_getErrorName()`, `ZSTD_getErrorCode()`, `ZSTD_getErrorString()`.
- Dependencies: `error_private.h`, `zstd_internal.h`, and `ZSTD_DEPS_NEED_MALLOC` to shape dependency shims.
- Integration role: thin external-facing wrapper layer mapping public zstd API calls to internal error/version macros and helpers.
- Risks: minimal logic here; correctness depends almost entirely on definitions coming from included headers. The `#undef ZSTD_isError` step matters because `zstd_internal.h` maps it to an inline macro and this TU must export a symbol.
- Study notes: this file is the canonical bridge from macro/inlined internals to externally linkable public functions.

## `sources/bpf-next/lib/zstd/common/zstd_deps.h`
- Purpose: kernel-adapted dependency shim replacing libc features with Linux or compiler builtins, and optionally exposing malloc/math/assert/debug facilities via feature defines.
- Important symbols/configuration: always-on `ZSTD_memcpy/memmove/memset`; optional blocks gated by `ZSTD_DEPS_NEED_MALLOC`, `ZSTD_DEPS_NEED_MATH64`, `ZSTD_DEPS_NEED_ASSERT`, `ZSTD_DEPS_NEED_IO`, `ZSTD_DEPS_NEED_STDINT`. `ZSTD_malloc/calloc` are stubbed to always fail.
- Dependencies: kernel headers like `linux/limits.h`, `linux/math64.h`, `linux/kernel.h`, `linux/printk.h`.
- Integration role: isolates the zstd codebase from libc and makes kernel integration explicit. Math and assert helpers are pulled in only when requested before inclusion.
- Risks: allocation macros intentionally returning `NULL` mean any path assuming default heap allocation will fail unless the caller provides custom memory or static workspace. Include-order matters because capability macros must be defined before inclusion.
- Study notes: the conditional sections explain the repo’s portability strategy: low-level code declares needs via macros, then this header materializes the minimal kernel-backed replacements.

## `sources/bpf-next/lib/zstd/common/zstd_internal.h`
- Purpose: shared internal definitions for compression/decompression/dict-building, including constants, normalization tables, small copy primitives, workspace heuristics, and selected private declarations.
- Important symbols/configuration: aliases `ZSTD_isError`, `FSE_isError`, `HUF_isError`; constants for frame/block format (`ZSTD_FRAMEIDSIZE`, `ZSTD_BLOCKHEADERSIZE`, `ZSTD_MAX_HUF_HEADER_SIZE`, `ZSTD_MAX_FSE_HEADERS_SIZE`); default FSE norm tables (`LL_defaultNorm`, `ML_defaultNorm`, `OF_defaultNorm`); copy helpers `ZSTD_copy8`, `ZSTD_copy16`, `ZSTD_wildcopy`, `ZSTD_limitCopy`; workspace heuristics `ZSTD_WORKSPACETOOLARGE_*`; `ZSTD_cpuSupportsBmi2()`.
- Dependencies: broad internal surface including `compiler.h`, `cpu.h`, `mem.h`, `debug.h`, `error_private.h`, `<linux/zstd.h>`, `fse.h`, `huf.h`, and `<linux/xxhash.h>`.
- Integration role: the cross-cutting internal contract that keeps compressor and decompressor logic consistent on table sizes, sequence encoding parameters, and low-level copy semantics.
- Risks: many constants are format-defining; changing them impacts compatibility or table sizing. `ZSTD_wildcopy()` intentionally overreads/overwrites up to `WILDCOPY_OVERLENGTH`, so callers must satisfy its overlap and slack preconditions.
- Study notes: this is the best file for understanding how FSE/HUF parameters fit into the larger zstd frame/block pipeline. The default norm arrays tie directly to sequence coding tables.

## `sources/bpf-next/lib/zstd/compress/clevels.h`
- Purpose: static preset table mapping zstd compression levels and rough source-size classes to `ZSTD_compressionParameters`.
- Important symbols/configuration: `ZSTD_MAX_CLEVEL` is `22`; `ZSTD_defaultCParameters[4][23]` covers four source-size buckets: `>256 KB`, `<=256 KB`, `<=128 KB`, `<=16 KB`. Each entry stores window/hash/chain/search/minMatch/targetLength/strategy-style fields in `ZSTD_compressionParameters`.
- Dependencies: `<linux/zstd.h>` for the parameter struct and strategy enum values.
- Integration role: policy/configuration data used by higher-level compression setup code to translate user-facing compression levels into concrete algorithm choices.
- Risks: pure data, but highly format/performance-sensitive. Any edits change compression ratio, speed, and memory behavior across all callers; comments are the only local schema for each tuple position.
- Study notes: the table shows the progression from `ZSTD_fast` through lazy/btopt/btultra strategies and how small-input presets reduce window/log settings.

## `sources/bpf-next/lib/zstd/compress/fse_compress.c`
- Purpose: implements FSE table construction, normalized-count serialization, table-log selection, count normalization, RLE special-table generation, and stream compression using a prepared CTable.
- Important symbols/configuration: `FSE_buildCTable_wksp()` builds the encoder table and symbol transforms; `FSE_NCountWriteBound()` / `FSE_writeNCount()` serialize normalized counts; `FSE_optimalTableLog_internal()` and `FSE_normalizeCount()` choose/prepare distribution tables; `FSE_buildCTable_rle()` handles single-symbol cases; `FSE_compress_usingCTable_generic()` is the main reverse-order bitstream encoder.
- Dependencies: `mem.h`, `debug.h`, `hist.h`, `bitstream.h`, `fse.h`, `error_private.h`, `zstd_deps.h`, `bits.h`.
- Integration role: encoder-side counterpart to `fse_decompress.c`; also reused by Huffman header compression (`huf_compress.c`) for weight-table encoding.
- Risks: table/workspace sizes and alignment are strict; normalization has tricky fallback logic (`FSE_normalizeM2()`) for corner cases where rounding would break invariants. Compression returns `0` both for “doesn’t fit” and some non-error incompressible situations, so callers must distinguish that from `FSE_isError()`.
- Study notes: the file’s performance work mirrors the decoder: low-probability symbols are treated specially, and the symbol spread path has a branch-reduced fast case. The encoder consumes input backwards because FSE emits a LIFO-style bitstream.

## `sources/bpf-next/lib/zstd/compress/hist.c`
- Purpose: histogram counting implementation for byte alphabets, including simple scalar counting and a faster workspace-based parallelized variant.
- Important symbols/configuration: `HIST_add()`, `HIST_count_simple()`, `HIST_count_parallel_wksp()`, `HIST_countFast_wksp()`, `HIST_count_wksp()`, and exported `HIST_isError()`.
- Dependencies: `mem.h` for `MEM_read32`, `debug.h`, `error_private.h`, `hist.h`, and `zstd_deps.h` transitively for memory ops.
- Integration role: foundational pre-pass for FSE and HUF compression. Symbol counts drive table-log selection, normalization, and incompressibility heuristics.
- Risks: “Fast”/simple variants trust input symbol bounds and may overrun if `*maxSymbolValuePtr` is too small. Workspace APIs require 4-byte alignment and exact minimum size. The parallel path is specialized for 256-symbol byte alphabets.
- Study notes: the optimized path splits counts into four 256-entry tables and processes 16 bytes per iteration via cached 32-bit loads, then merges counts to reduce contention and improve OoO execution.

## `sources/bpf-next/lib/zstd/compress/hist.h`
- Purpose: public header for histogram counting helpers used by entropy encoders.
- Important symbols/configuration: declares `HIST_count()`, `HIST_count_wksp()`, `HIST_countFast()`, `HIST_countFast_wksp()`, `HIST_count_simple()`, `HIST_add()`, and workspace constants `HIST_WKSP_SIZE_U32` / `HIST_WKSP_SIZE`.
- Dependencies: `zstd_deps.h` for `size_t`.
- Integration role: narrow API layer between generic histogram generation and FSE/HUF compression code.
- Risks: comments explicitly mark several APIs as unsafe if source bytes exceed the max symbol value. The header promises functions (`HIST_count`, `HIST_countFast`) whose implementations are not visible in this prompt, so behavior beyond the documented contract should not be assumed here.
- Study notes: useful as the contract/spec companion to `hist.c`; it makes the safety/performance tradeoffs explicit.

## `sources/bpf-next/lib/zstd/compress/huf_compress.c`
- Purpose: Huffman encoder implementation, including weight-table compression, canonical CTable construction, table serialization/deserialization, repeated-table heuristics, and 1X/4X bitstream encoders with optional BMI2 dispatch.
- Important symbols/configuration: workspace alignment helper `HUF_alignUpWorkspace()`; `HUF_compressWeights()` uses FSE to compress Huffman weights; `HUF_readCTableHeader()` / `HUF_writeCTableHeader()` and `HUF_writeCTable_wksp()` / `HUF_readCTable()` handle serialized table format; tree-building pipeline `HUF_sort()`, `HUF_buildTree()`, `HUF_setMaxHeight()`, `HUF_buildCTableFromTree()`, `HUF_buildCTable_wksp()`; stream encoder types/functions `HUF_CStream_t`, `HUF_addBits()`, `HUF_flushBits()`, `HUF_compress1X_usingCTable_internal_body()`, `HUF_compress4X_usingCTable_internal()`; top-level orchestration in `HUF_compress_internal()`.
- Dependencies: `zstd_deps.h`, `compiler.h`, `bitstream.h`, `hist.h`, `fse.h`, `huf.h`, `error_private.h`, `bits.h`.
- Integration role: primary literals Huffman compressor for zstd. It layers histogramming, canonical tree derivation, FSE-compressed table headers, and single-/four-stream payload encoders. It also owns repeat-table reuse heuristics for better block-to-block performance.
- Risks: many paths return `0` for intentionally skipped/incompressible output rather than error; callers must interpret that correctly. Workspace sizes and alignment are critical. The custom `HUF_CStream_t` bit layout differs from generic `BIT_CStream_t`, so mixing abstractions would be unsafe. `HUF_setMaxHeight()` is subtle canonical-tree repair logic and a likely hotspot for correctness regressions.
- Study notes: this file is the clearest view of how zstd compresses literal Huffman tables: build canonical code lengths from counts, optionally compress those code lengths with FSE, then encode payload with aggressive unrolling and split bit containers for ILP.
