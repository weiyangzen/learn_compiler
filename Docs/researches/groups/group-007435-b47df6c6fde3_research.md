## `sources/mold/third-party/zstd/examples/common.h`
- Purpose/role: header-only utility layer for the example programs; wraps file sizing, file I/O, allocation, and zstd error checking in `*_orDie()` helpers plus `CHECK` / `CHECK_ZSTD`. Important symbols are `COMMON_ErrorCode`, `HEADER_FUNCTION`, `fsize_orDie()`, `mallocAndLoadFile_orDie()`, and `saveFile_orDie()`. Depends on libc file APIs, `stat(2)`, and public zstd API for `ZSTD_isError()` / `ZSTD_getErrorName()`.
- Risks/study notes: all helpers terminate the process on failure, so examples are intentionally non-library-grade. `loadFile_orDie()` and `fsize_orDie()` reject files that cannot round-trip from `off_t` to `size_t`, which is a useful large-file guard but means no graceful handling path exists.

## `sources/mold/third-party/zstd/examples/dictionary_compression.c`
- Purpose/role: example CLI for compressing multiple files with one pre-trained dictionary loaded once into a reusable `ZSTD_CDict`. Key flow is `createCDict_orDie()` -> per-file `compress()` using `ZSTD_createCCtx()` + `ZSTD_compress_usingCDict()` -> write `filename.zst`. Depends on `common.h` and public dictionary APIs from `zstd.h`.
- Risks/study notes: output naming is naive (`.zst` suffix append only) and compression loads each whole file into memory. Comments note the simple API writes dict ID and content size but not checksum; the advanced CCtx path is the extension point.

## `sources/mold/third-party/zstd/examples/dictionary_decompression.c`
- Purpose/role: inverse example using one shared `ZSTD_DDict` to decode multiple files entirely in memory. Important symbols are `createDict_orDie()`, `decompress()`, `ZSTD_getFrameContentSize()`, `ZSTD_getDictID_fromDDict()`, `ZSTD_getDictID_fromFrame()`, and `ZSTD_decompress_usingDDict()`.
- Risks/study notes: this requires frames with known content size in the header and explicitly rejects `ZSTD_CONTENTSIZE_UNKNOWN`. It verifies frame dict ID before decode, which is a good study point for understanding zstd dictionary framing expectations.

## `sources/mold/third-party/zstd/examples/multiple_simple_compression.c`
- Purpose/role: demonstrates reusing one `ZSTD_CCtx` and large shared input/output buffers across many whole-file compressions. The `resources` struct centralizes `fBuffer`, `cBuffer`, their capacities, and `cctx`; `createResources_orDie()` scans argv to size them from the largest input.
- Risks/study notes: memory sizing is based on max file size across inputs, so peak memory is bounded by the largest file but every file is still fully loaded. `compressFile_orDie()` uses fixed compression level `1` via `ZSTD_compressCCtx()`, making this mainly a context-reuse example rather than parameter-tuning example.

## `sources/mold/third-party/zstd/examples/multiple_streaming_compression.c`
- Purpose/role: streaming multi-file compressor that reuses a single `ZSTD_CCtx` and stream-sized buffers from `ZSTD_CStreamInSize()` / `ZSTD_CStreamOutSize()`. `createResources_orDie()` also sets sticky CCtx parameters (`ZSTD_c_compressionLevel`, `ZSTD_c_checksumFlag`), and `compressFile_orDie()` resets only session state with `ZSTD_CCtx_reset(..., ZSTD_reset_session_only)`.
- Risks/study notes: output name buffer is manually resized and built with `memset` + `strcat`, so this is demo code rather than hardened path handling. The sticky-parameter plus per-file session reset pattern is the main integration lesson.

## `sources/mold/third-party/zstd/examples/simple_compression.c`
- Purpose/role: minimal one-file whole-buffer compression example using `ZSTD_compress()`. Core steps are load whole file, allocate `ZSTD_compressBound()`, compress at level `1`, and save `filename.zst`.
- Risks/study notes: simplest API path but least scalable because it reads the entire source into memory and allocates worst-case output space. Good baseline before studying context reuse or streaming variants.

## `sources/mold/third-party/zstd/examples/simple_decompression.c`
- Purpose/role: minimal whole-buffer decompression example using `ZSTD_decompress()`. It reads frame content size from the header with `ZSTD_getFrameContentSize()`, allocates exactly that much, and validates returned decompressed size against the header.
- Risks/study notes: only works when the compressed frame stored original size; otherwise it aborts. It decodes into memory only and does not emit the restored bytes, so it is more a validation sample than a usable decompression tool.

## `sources/mold/third-party/zstd/examples/streaming_compression.c`
- Purpose/role: single-file streaming compressor with optional compression level and worker count from argv. Important configuration is `ZSTD_c_compressionLevel`, `ZSTD_c_checksumFlag`, and conditionally `ZSTD_c_nbWorkers`; the loop drives `ZSTD_compressStream2()` with `ZSTD_e_continue` / `ZSTD_e_end`.
- Risks/study notes: multithreading support is opportunistic; if linked libzstd lacks it, the code falls back to single-thread mode after a warning. The example is valuable for framing semantics and chunked flush behavior rather than filename handling.

## `sources/mold/third-party/zstd/examples/streaming_compression_thread_pool.c`
- Purpose/role: extends the streaming example to compress many files concurrently with `pthread`s, optionally sharing a zstd internal `ZSTD_threadPool` when `ZSTD_STATIC_LINKING_ONLY` exposes `ZSTD_CCtx_refThreadPool()`. `compress_args_t` carries per-job file/level data and optional shared pool pointer.
- Risks/study notes: each job still hardcodes `nbThreads = 16`, so external `POOL_SIZE` only controls shared pool size, not per-frame worker parameter. Error handling around `pthread_create()` is absent, and ownership is manual (`outName` freed inside worker), so this is illustrative concurrency code, not hardened production code.

## `sources/mold/third-party/zstd/examples/streaming_decompression.c`
- Purpose/role: streaming decompressor that reads one or more concatenated zstd frames from a file and writes decompressed bytes to `stdout`. Core APIs are `ZSTD_DStreamInSize()`, `ZSTD_DStreamOutSize()`, `ZSTD_createDCtx()`, and `ZSTD_decompressStream()`.
- Risks/study notes: `fout` is `stdout` but is still passed to `fclose_orDie()`, which closes standard output; acceptable for a short-lived CLI, but notable if adapted elsewhere. It treats nonzero final `lastRet` at EOF as truncation, which is the key correctness check to keep.

## `sources/mold/third-party/zstd/examples/streaming_memory_usage.c`
- Purpose/role: diagnostic example that estimates and prints compression/decompression stream memory usage across levels, optionally constraining `windowLog` parsed by `readU32FromChar()`. Uses static-linking-only APIs like `ZSTD_createCCtxParams()`, `ZSTD_estimateCStreamSize_usingCCtxParams()`, and `ZSTD_estimateDStreamSize_fromFrame()`.
- Risks/study notes: it intentionally forces “max memory” cases by omitting pledged source size and by decoding frames without stored decompressed size. This is a tuning/inspection tool, not a codec example; the study value is in how parameter objects and estimator APIs line up with actual `ZSTD_sizeof_*()` results.

## `sources/mold/third-party/zstd/lib/Makefile`
- Purpose/role: top-level build/install logic for libzstd static and shared libraries, parameterized by feature toggles like `ZSTD_LIB_COMPRESSION`, `ZSTD_LIB_DECOMPRESSION`, `ZSTD_LIB_DICTBUILDER`, and `ZSTD_LIB_DEPRECATED`. It assembles source lists from `libzstd.mk`, supports cached object directories keyed by flags, switches default threading policy by library kind, and handles platform-specific soname / extension rules.
- Risks/study notes: threading semantics are subtle: dynamic builds default to `-DZSTD_MULTITHREAD` and `-pthread`, static builds default to single-threaded unless `-mt` is requested. Installation and pkg-config generation are extensive; when studying ABI/build behavior, this file is the main source for which objects, flags, and symlink names get exposed.

## `sources/mold/third-party/zstd/lib/common/allocations.h`
- Purpose/role: internal allocation shim around `ZSTD_customMem`, providing `ZSTD_customMalloc()`, `ZSTD_customCalloc()`, and `ZSTD_customFree()`. It bridges public custom allocator hooks from `zstd.h` to internal code using either user-provided callbacks or default `ZSTD_malloc` / `ZSTD_calloc` / `ZSTD_free`.
- Risks/study notes: `ZSTD_customCalloc()` implements zeroing manually when only `customAlloc` exists, assuming the returned pointer is writable and not null before `ZSTD_memset()`. This header is central when tracing workspace ownership and allocator propagation through multithreaded or dictionary-building code.

## `sources/mold/third-party/zstd/lib/common/bits.h`
- Purpose/role: portable bit-operations utility layer for trailing/leading zero counts, high-bit lookup, byte-common-prefix counting, and rotate-right helpers. It uses compiler intrinsics when available and De Bruijn fallbacks otherwise; notable exported internal helpers are `ZSTD_countTrailingZeros32/64()`, `ZSTD_countLeadingZeros32/64()`, `ZSTD_NbCommonBytes()`, and `ZSTD_highbit32()`.
- Risks/study notes: nearly every function asserts nonzero input, so callers must uphold that contract. Endianness-sensitive `ZSTD_NbCommonBytes()` is a core primitive for match finding and entropy parsing, so understanding it helps explain cross-platform codec behavior.

## `sources/mold/third-party/zstd/lib/common/bitstream.h`
- Purpose/role: inline implementation of FSE/HUF reverse-direction bitstream encoding/decoding. Key types are `BIT_CStream_t` and `BIT_DStream_t`; major APIs are `BIT_initCStream()`, `BIT_addBits()`, `BIT_flushBits()`, `BIT_closeCStream()`, `BIT_initDStream()`, `BIT_readBits()`, and `BIT_reloadDStream()`.
- Risks/study notes: this code is performance-critical and intentionally split into safe and unsafe variants (`Fast` functions) with strict preconditions around bit counts and buffer state. End-mark handling, partial-buffer reload logic, and reverse-order semantics are the main study points because higher-level FSE/HUF logic depends on them exactly.

## `sources/mold/third-party/zstd/lib/common/compiler.h`
- Purpose/role: central compiler/target portability header defining inlining, noinline, target attributes, prefetching, branch prediction, alignment, sanitizer workarounds, and selected SIMD feature macros. Important macros include `FORCE_INLINE_TEMPLATE`, `MEM_STATIC`, `BMI2_TARGET_ATTRIBUTE`, `LIKELY`/`UNLIKELY`, `ZSTD_FALLTHROUGH`, and sanitizer-specific pointer helpers like `ZSTD_wrappedPtrAdd()`.
- Risks/study notes: this file directly shapes codegen and UB/sanitizer behavior, so build flags materially affect semantics and performance. The pointer-overflow and ASAN/MSAN sections are especially relevant when investigating “intentional UB avoidance” in decompression hot paths.

## `sources/mold/third-party/zstd/lib/common/cpu.h`
- Purpose/role: x86 CPUID feature detection wrapper with compiler-specific inline assembly fallbacks and per-feature predicates such as `ZSTD_cpuid_bmi2()` and `ZSTD_cpuid_avx2()`. `ZSTD_cpuid_t` stores the relevant leaf/register values from CPUID leaves 1 and 7.
- Risks/study notes: this is only meaningful on x86-family targets; non-x86 builds return zeroed feature words. Clang/MSVC PIC and reserved-register quirks are handled explicitly, which matters when reasoning about runtime dispatch correctness.

## `sources/mold/third-party/zstd/lib/common/debug.c`
- Purpose/role: single-definition translation unit for the global runtime debug verbosity variable `g_debuglevel` when tracing is compiled in. It exists largely to give `debug.h`’s macros a shared storage location.
- Risks/study notes: the variable is intentionally omitted for Linux-kernel or nontracing builds to avoid empty translation units and needless symbols. There is no synchronization around `g_debuglevel`.

## `sources/mold/third-party/zstd/lib/common/debug.h`
- Purpose/role: internal debug/assert/tracing control header. It defines `DEBUG_STATIC_ASSERT`, the `DEBUGLEVEL` model, optional dependency injection via `zstd_deps.h`, and runtime trace macros `RAWLOG` / `DEBUGLOG`.
- Risks/study notes: runtime tracing exists only for `DEBUGLEVEL >= 2`, and `g_debuglevel` is process-global and not thread-safe. Many internal error macros depend on `RAWLOG`, so this header quietly affects observability across the library.

## `sources/mold/third-party/zstd/lib/common/entropy_common.c`
- Purpose/role: shared entropy helpers for FSE and HUF, including public error/version wrappers plus core table-stat deserializers `FSE_readNCount*()` and `HUF_readStats*()`. It integrates low-level bit helpers, `mem.h` loads, workspace-based FSE decompression, and optional BMI2-specialized bodies.
- Risks/study notes: header parsing is dense and correctness-sensitive; there are many corruption checks around table logs, symbol counts, and implied final weights. This is a good place to study how zstd parses entropy tables before actual block decode.

## `sources/mold/third-party/zstd/lib/common/error_private.c`
- Purpose/role: embeds the canonical internal error-string table via `ERR_getErrorString()`, mapping `ZSTD_ErrorCode` values to human-readable text. `ZSTD_STRIP_ERROR_STRINGS` can collapse all messages to one stripped placeholder.
- Risks/study notes: this is the single binary source of strings, so it matters for binary size and diagnostics but not algorithmic behavior. The switch includes some “unstable” internal errors that may change across versions.

## `sources/mold/third-party/zstd/lib/common/error_private.h`
- Purpose/role: private error-code utilities and return macros layered on public `zstd_errors.h`. Key pieces are `ERROR(name)`, `ERR_isError()`, `ERR_getErrorCode()`, `ERR_getErrorName()`, and the debug-aware control macros `RETURN_ERROR_IF`, `RETURN_ERROR`, and `FORWARD_IF_ERROR`.
- Risks/study notes: this header standardizes the internal convention that errors are negative `size_t` values cast from `ZSTD_ErrorCode`. Many internal functions rely on these macros for both control flow and optional debug logging, so understanding them simplifies reading the rest of the library.

## `sources/mold/third-party/zstd/lib/common/fse.h`
- Purpose/role: main public-plus-static header for Finite State Entropy, exposing version/error APIs, table normalization and serialization functions, CTable/DTable sizing macros, and inlined symbol encode/decode state machines when `FSE_STATIC_LINKING_ONLY` is set. Critical internal types are `FSE_CState_t`, `FSE_DState_t`, `FSE_symbolCompressionTransform`, and `FSE_decode_t`.
- Risks/study notes: the header mixes public API declarations with large inline implementation blocks and compile-time constants that heavily constrain valid table logs and workspace sizing. Reverse bitstream order and static-allocation macros are the main concepts to lock down before reading concrete compressor/decompressor code.

## `sources/mold/third-party/zstd/lib/common/fse_decompress.c`
- Purpose/role: concrete FSE decompression implementation: builds decode tables from normalized counts and decodes compressed symbols through a two-state loop. Main units are `FSE_buildDTable_internal()`, `FSE_decompress_usingDTable_generic()`, and workspace-driven `FSE_decompress_wksp_bmi2()`.
- Risks/study notes: fast/slow decode selection hinges on `fastMode` in the DTable header, and correctness depends on careful `BIT_reloadDStream()` state transitions. Workspace layout is manual and size-checked; that makes this file important for ABI-adjacent memory sizing and corruption handling.

## `sources/mold/third-party/zstd/lib/common/huf.h`
- Purpose/role: main Huffman codec header for zstd’s entropy layer, exposing bounds, workspace sizes, repeat-table modes, table read/write APIs, and decompression entry points. Important configuration includes `HUF_TABLELOG_MAX`, `HUF_WORKSPACE_SIZE`, `HUF_flags_e`, and static DTable/CTable sizing macros.
- Risks/study notes: this header is API-dense and mixes compression heuristics, workspace contracts, and decoder selection knobs. `HUF_flags_bmi2`, `HUF_flags_disableAsm`, and `HUF_flags_disableFast` are especially relevant when tracing platform-specific decode behavior.

## `sources/mold/third-party/zstd/lib/common/mem.h`
- Purpose/role: foundational portability layer for integer typedefs, endianness detection, unaligned loads/stores, and byteswaps. Key exported internal helpers are `MEM_read*`, `MEM_write*`, little-/big-endian variants, `MEM_swap32/64`, and architecture queries like `MEM_isLittleEndian()`.
- Risks/study notes: `MEM_FORCE_MEMORY_ACCESS` selects between portable `memcpy`, aligned-attribute access, or direct aliasing; that choice can materially affect correctness/performance on strict-alignment targets. Nearly all compression and entropy code depends on these primitives, making this one of the highest-leverage files to understand.

## `sources/mold/third-party/zstd/lib/common/pool.c`
- Purpose/role: internal job thread pool used when `ZSTD_MULTITHREAD` is enabled, with fallback synchronous stubs otherwise. In MT builds, `POOL_ctx` tracks worker threads, a circular job queue, busy counts, mutex/condvars, and shutdown state; public entry points include `POOL_create[_advanced]()`, `POOL_add()`, `POOL_tryAdd()`, `POOL_resize()`, `POOL_joinJobs()`, and `POOL_free()`.
- Risks/study notes: concurrency semantics are subtle, especially `threadLimit` versus `threadCapacity`, queue-full behavior when `queueSize == 0`, and shutdown while jobs remain. In non-MT builds the API becomes synchronous no-op scaffolding, so callers must not assume background execution.

## `sources/mold/third-party/zstd/lib/common/pool.h`
- Purpose/role: public internal interface for the thread pool abstraction used by multithreaded zstd components. It declares opaque `POOL_ctx`, allocator-aware creation, queueing, resizing, and memory-size inspection functions plus the `POOL_function` callback type.
- Risks/study notes: ownership/lifetime of `opaque` is entirely the caller’s responsibility because jobs may run asynchronously. Queue size is fixed after creation; only thread count can change.

## `sources/mold/third-party/zstd/lib/common/portability_macros.h`
- Purpose/role: macro-only portability and feature-detection header shared by C and assembly. It defines `__has_*` compatibility shims, sanitizer detection, BMI2 static/dynamic dispatch flags, assembly enablement gates, symbol-hiding helpers, and CET end-branch macros.
- Risks/study notes: because this header must remain C/ASM-safe, it only encodes decisions, not logic. `DYNAMIC_BMI2` and `ZSTD_ENABLE_ASM_X86_64_BMI2` are especially important for understanding why some optimized codepaths or assembly objects are compiled at all.

## `sources/mold/third-party/zstd/lib/common/threading.c`
- Purpose/role: platform glue for `threading.h`, primarily providing a Windows pthread-like wrapper around `_beginthreadex`, condition variables, and join semantics, plus debug-mode heap-backed mutex/condvar wrappers for POSIX. `g_ZSTD_threading_useless_symbol` prevents empty TU warnings.
- Risks/study notes: Windows thread creation carefully synchronizes argument handoff so the stack-allocated startup struct is safe, which is the main correctness detail here. POSIX debug wrappers intentionally allocate synchronization objects indirectly so misuse is more visible under crashes or sanitizers.

## `sources/mold/third-party/zstd/lib/common/threading.h`
- Purpose/role: portability façade that maps zstd’s internal `ZSTD_pthread_*` API to Windows, POSIX, or no-thread stubs depending on `ZSTD_MULTITHREAD` and platform. It defines mutex/condvar/thread types and wrappers differently for normal POSIX versus `DEBUGLEVEL >= 1`.
- Risks/study notes: debug POSIX mode changes types from values to pointers, so code relying on layout assumptions would break; fortunately callers use the abstraction. In non-MT builds there is intentionally no real thread type, reinforcing that higher layers must compile away MT assumptions.

## `sources/mold/third-party/zstd/lib/common/xxhash.c`
- Purpose/role: thin instantiation TU for xxHash by defining `XXH_STATIC_LINKING_ONLY` and `XXH_IMPLEMENTATION` before including `xxhash.h`. It exists to emit the actual xxHash function bodies once.
- Risks/study notes: all meaningful logic is in `xxhash.h`, not here. From a build/integration perspective this file is the anchor that turns header-provided implementation into linked objects.
