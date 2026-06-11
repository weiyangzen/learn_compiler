## `sources/mold/third-party/zstd/programs/benchzstd.c`
- Purpose: implements in-memory zstd benchmarking for compression, decompression, synthetic data, and file-backed benchmark loading. It is the executable-side orchestration around `ZSTD_CCtx`/`ZSTD_DCtx`, timing helpers, and display/reporting.
- Important symbols/configuration: `BMK_initAdvancedParams()` defines defaults for mode, timing, worker count, LDM knobs, literal compression mode, and row match finder; `BMK_initCCtx()` and `BMK_initDCtx()` materialize those settings into zstd contexts; `BMK_benchMemAdvancedNoAlloc()` is the core hot path that partitions source data into blocks, runs timed compression/decompression via `BMK_benchTimedFn()`, computes speeds, and verifies decode integrity with `XXH64`.
- Dependencies: tightly coupled to `benchfn.h`/`timefn.h` timed-execution APIs, `util.h` filesystem/memory helpers, `datagen.h` and `lorem.h` synthetic corpus generation, and the static-linking-only zstd parameter surface from `../lib/zstd.h`.
- Integration role: this is the engine behind CLI benchmarking and parameter-grilling flows; `BMK_benchFilesAdvanced()` loads real files, `BMK_syntheticTest()` creates synthetic corpora, and `BMK_benchMem[Advanced]()` exposes a reusable programmatic benchmark API.
- Risks: many helpers abort/exit on internal misuse (`CHECK_Z`, `formatString_u()`), so this code is library-unfriendly; block metadata sizing depends on `fileSizes` consistency but does not fully validate sum equality; decode-only mode reallocates the result buffer based on `ZSTD_findDecompressedSize()`, so malformed or huge inputs can fail early; several static buffers / progress displays are CLI-oriented rather than thread-safe.
- Study notes: read `BMK_benchMemAdvancedNoAlloc()` as the central control loop; note the split between benchmark setup (`BMK_benchParams_t`) and timed execution, and the special handling for decode-only mode where the source is treated as precompressed frames.

## `sources/mold/third-party/zstd/programs/benchzstd.h`
- Purpose: public interface for the benchmark subsystem.
- Important symbols/configuration: `BMK_benchResult_t` carries compressed size, compression speed, decompression speed, and compression-memory estimate; `VARIANT_ERROR_RESULT` wraps results in `BMK_benchOutcome_t`; `BMK_mode_t` selects compress/decompress coverage; `BMK_advancedParams_t` exposes benchmarking duration, block partitioning, worker count, LDM controls, literal compression mode, and row match finder.
- Dependencies: includes static-linking-only zstd declarations for `ZSTD_compressionParameters` and `ZSTD_ParamSwitch_e`.
- Integration role: defines the ABI between the CLI/front-end code and `benchzstd.c`, especially the advanced benchmark entrypoints `BMK_benchFilesAdvanced()` and `BMK_benchMemAdvanced()`.
- Risks: comments and enum values are slightly inconsistent in places (`BMK_mode_t` comment says `1: compress only 2: decode only`, but enum names are `decodeOnly=1`, `compressOnly=2`); callers must honor the tagged-result contract before dereferencing results.
- Study notes: the header makes clear that benchmark code is intended for CLI-style consumers but still exposes a reasonably structured API for embedding in parameter search tools.

## `sources/mold/third-party/zstd/programs/datagen.c`
- Purpose: generates deterministic compressible data for benchmarks/tests, either into memory or to stdout.
- Important symbols/configuration: `RDG_rand()` is the local PRNG; `RDG_fillLiteralDistrib()` builds the literal distribution table; `RDG_genBlock()` mixes literals and backreferences based on `matchProba`; `RDG_genBuffer()` is the memory API and `RDG_genStdout()` is the streaming API using a 32 KB rolling dictionary and 128 KB output blocks.
- Dependencies: uses `platform.h` for binary stdout mode, `mem.h` integer typedefs, and standard allocation/IO routines.
- Integration role: supplies repeatable synthetic corpora to `benchzstd.c` and likely CLI data-generation commands.
- Risks: probability handling is intentionally approximate and includes special sparse-content behavior when `matchProba >= 1.0`; comments note a memory-sanitizer false positive around literal-table initialization; API assumes caller-provided output buffers are valid and large enough.
- Study notes: this generator is modeling LZ-style locality rather than cryptographic randomness; understanding `RDG_genBlock()` is enough to understand the shape of produced data.

## `sources/mold/third-party/zstd/programs/datagen.h`
- Purpose: C/C++ compatible declaration header for synthetic data generation.
- Important symbols/configuration: exports `RDG_genBuffer()` and `RDG_genStdout()` with deterministic `(matchProba, litProba, seed)` semantics documented in comments.
- Dependencies: minimal, only `stddef.h`.
- Integration role: small shared interface used by benchmarking and any CLI command that emits synthetic corpora.
- Risks: API contract relies on caller discipline for buffer sizing and sensible probability ranges; no error return path is exposed.
- Study notes: the documentation clarifies intended semantics better than the implementation comments, especially that `litProba == 0.0` selects an internal default.

## `sources/mold/third-party/zstd/programs/dibio.c`
- Purpose: dictionary-builder I/O and training orchestration for zstd dictionaries from sample files.
- Important symbols/configuration: `DiB_loadFiles()` loads whole files or fixed-size chunks as training samples; `DiB_shuffle()` randomizes file order to reduce locality bias when memory limits truncate the sample set; `DiB_fileStats()` computes sample counts and load size; `DiB_trainFromFiles()` selects legacy / cover / fastCover training APIs, enforces memory/sample-count constraints, optionally optimizes parameters, and writes the resulting dictionary.
- Dependencies: uses `util.h` for file sizing, `timefn.h` for throttled display, `../lib/zdict.h` training APIs via `dibio.h`, and `zstd_errors.h` for error reporting.
- Integration role: this is the CLI-facing glue between filesystem samples and `ZDICT_*` training entrypoints.
- Risks: hard-fails with `exit()` via `EXM_THROW`, so not reusable as a library component; shuffling mutates the caller’s filename table in place; training rejects very small sample sets and truncates large samples to `SAMPLESIZE_MAX`, which can surprise callers if they expect full-file training.
- Study notes: the important control decisions are memory budgeting (`MEMMULT`/`COVER_MEMMULT`/`FASTCOVER_MEMMULT`) and the sample-loading model; the actual training algorithm lives in libzstd, not here.

## `sources/mold/third-party/zstd/programs/dibio.h`
- Purpose: public declaration for dictionary training from files.
- Important symbols/configuration: `DiB_trainFromFiles()` accepts output path, max dictionary size, input file list, chunking size, one of three parameter structs (`legacy`, `cover`, `fastCover`), an optimization flag, and a manual memory limit.
- Dependencies: includes static-linking-only `../lib/zdict.h`.
- Integration role: the CLI or higher-level tools call this one function to drive dictionary training; implementation details remain hidden in `dibio.c`.
- Risks: header explicitly documents single-threaded/console-style behavior with `exit()` and stderr printing; this is not a safe generic library API.
- Study notes: the signature shows mutually exclusive training modes encoded by nullable parameter pointers rather than a tagged union.

## `sources/mold/third-party/zstd/programs/fileio.c`
- Purpose: main CLI file processing engine for compression, decompression, passthrough, frame listing, destination-name derivation, signal handling, dictionary loading, and multi-file orchestration across zstd/gzip/xz-lzma/lz4 formats.
- Important symbols/configuration: `FIO_createPreferences()` and `FIO_createContext()` initialize runtime knobs and file-batch state; `FIO_createCResources()` / `FIO_createDResources()` build zstd contexts, dictionaries, and async IO pools; `FIO_compressZstdFrame()` contains the core streaming compression loop plus adaptive compression-level tuning; `FIO_decompressFrames()` dispatches by magic number to zstd/gz/lzma/lz4 decoders or pass-through; `FIO_listMultipleFiles()` parses frame headers manually for `--list`.
- Dependencies: central integration point for `fileio_asyncio.h`, `fileio_common.h`, `fileio_types.h`, `util.h`, `timefn.h`, zstd static APIs, optional zlib/lzma/lz4 backends, and platform-specific file APIs/mmap.
- Integration role: this is effectively the CLI runtime for file-based operations. It translates user preferences into backend parameters, manages file lifecycle and metadata propagation, selects codecs, and uses async read/write pools to overlap IO with codec work.
- Risks: many paths `exit()` on error via `EXM_THROW`; static destination-name buffers in `FIO_determineCompressedName()` / `FIO_determineDstName()` are not thread-safe; signal handlers manipulate global state (`g_artefact`); patch-from mode mutates memory limits and compression params dynamically; multiple-file concat mode intentionally loses filename/dir metadata; format support is heavily compile-time-gated by feature macros.
- Study notes: for compression, follow `FIO_compressFilename()` -> `FIO_createCResources()` -> `FIO_compressFilename_srcFile()` -> `FIO_compressZstdFrame()`; for decompression, follow `FIO_decompressFilename()` -> `FIO_decompressFrames()`. The file also doubles as a format multiplexer and metadata-preserving file copier, not just a zstd wrapper.

## `sources/mold/third-party/zstd/programs/fileio.h`
- Purpose: exported API for file-based compression/decompression/listing and runtime preference management.
- Important symbols/configuration: declares special pseudo-filenames (`stdinmark`, `stdoutmark`, `nulmark`), canonical suffixes for zstd/gzip/xz/lzma/lz4, preference setters for almost every CLI/runtime option, and single-/multi-file operation entrypoints.
- Dependencies: depends on `fileio_types.h`, `util.h` for `FileNamesTable`, and static-linking-only zstd declarations.
- Integration role: stable surface used by CLI argument parsing code to configure and invoke `fileio.c`.
- Risks: API exposes many mutating setters rather than immutable configs, so correctness depends on caller sequencing; the pseudo-filename markers are implementation-specific magic constants that must be used consistently.
- Study notes: this header cleanly separates policy setup (`FIO_set*`) from execution (`FIO_compress*`, `FIO_decompress*`, `FIO_listMultipleFiles`).

## `sources/mold/third-party/zstd/programs/fileio_asyncio.c`
- Purpose: implements asynchronous read/write pools and sparse-write support used by file compression/decompression.
- Important symbols/configuration: `AIO_fwriteSparse()` detects zero runs and converts them into seeks when sparse output is enabled; `IOPoolCtx_t` jobs are created by `AIO_IOPool_init()` and optionally backed by a single-worker thread pool; write side centers on `AIO_WritePool_enqueueAndReacquireWriteJob()`, read side on `AIO_ReadPool_fillBuffer()` and ordered completion tracking via `waitingOnOffset`.
- Dependencies: uses `pool.h` and `threading.h` from libzstd common utilities, plus `fileio_common.h` macros and `FIO_prefs_t`.
- Integration role: provides the buffering/overlap layer beneath `fileio.c`, abstracting whether IO happens synchronously or on helper threads while preserving a simple FILE*-based interface.
- Risks: async support only exists with `ZSTD_MULTITHREAD`; ordering logic is careful but stateful, relying on mutex/cond correctness and offset tracking; sparse writes depend on seeking behavior and can fail on unsupported filesystems; worker functions call `EXM_THROW`, so an IO thread can terminate the process directly.
- Study notes: the design is not generic async IO in the kernel sense; it is a bounded job-pool abstraction with one reader and one writer thread, plus buffer ownership discipline that lets codec code treat input/output as contiguous chunks.

## `sources/mold/third-party/zstd/programs/fileio_asyncio.h`
- Purpose: declares async IO pool data structures and APIs.
- Important symbols/configuration: `MAX_IO_JOBS` bounds queue depth; `IOPoolCtx_t` stores thread-pool state, shared available-job stack, mutex, active file, and job buffer sizing; `ReadPoolCtx_t` adds EOF tracking, ordered-completion bookkeeping, coalescing buffer, and completion condition variable; `WritePoolCtx_t` adds sparse-write skip state; `IOJob_t` is the per-buffer work unit.
- Dependencies: includes libzstd common threading/pool headers, platform helpers, and `fileio_types.h`.
- Integration role: defines the ABI between `fileio.c` and the async implementation.
- Risks: structs are public and mutable, but comments imply callers should treat most fields as internal; misuse could violate invariants around buffer ownership or job ordering.
- Study notes: the header documents the intended abstraction clearly: consumer code should use the accessor functions rather than manipulate pool internals directly.

## `sources/mold/third-party/zstd/programs/fileio_common.h`
- Purpose: shared macros/utilities for file IO modules.
- Important symbols/configuration: display macros (`DISPLAYLEVEL`, `DISPLAY_PROGRESS`, `DISPLAY_SUMMARY`), refresh-rate gating for progress updates, `EXM_THROW`/`CHECK` wrappers, numeric size macros, and `LONG_SEEK`/`LONG_TELL` portability shims for large-file seeking across libc/Windows variants.
- Dependencies: depends on `fileio_types.h`, `platform.h`, `timefn.h`, and zstd error helpers reachable through callers.
- Integration role: normalizes logging, fatal-error behavior, progress semantics, and large-file seek behavior across `fileio.c` and `fileio_asyncio.c`.
- Risks: macro-heavy style can obscure control flow; `EXM_THROW` exits the process; progress/display behavior depends on global `g_display_prefs` and `g_displayClock`.
- Study notes: this header is operationally important despite being “just macros” because it defines the user-visible error/reporting model and the portability layer for frame-listing seeks.

## `sources/mold/third-party/zstd/programs/fileio_types.h`
- Purpose: shared type definitions for file IO preferences, display settings, compression format selection, and dictionary buffer ownership.
- Important symbols/configuration: `FIO_display_prefs_t` controls verbosity/progress policy; `FIO_compressionType_t` selects zstd/gzip/xz/lzma/lz4; `FIO_prefs_t` aggregates algorithm flags, IO behavior, resource limits, patch-from mode, pass-through behavior, and dict mmap policy; `FIO_Dict_t` tracks dictionary buffer pointer/size/type and a Windows handle when mmapped.
- Dependencies: requires static-linking-only zstd enums and parameter types.
- Integration role: shared configuration schema consumed by `fileio.h`, `fileio.c`, and `fileio_asyncio.*`.
- Risks: `FIO_prefs_t` mixes algorithmic, IO, and resource concerns into one mutable struct, so invalid combinations are possible and are policed later by runtime checks rather than by type structure.
- Study notes: this file is the best compact overview of all runtime knobs exposed by the CLI-side file processing code.
