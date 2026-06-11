## `sources/llvm-project/llvm/lib/Support/rpmalloc/rpmalloc.c`
- Purpose: full C implementation of LLVM’s bundled `rpmalloc`, a lock-free/thread-caching allocator with small/medium/large/huge allocation paths, per-thread heaps, span caches, optional global cache, platform-specific mmap/unmap, and optional stats/assert/override/preload behavior.
- Important configuration: compile-time macros drive major behavior: `ENABLE_THREAD_CACHE`, `ENABLE_GLOBAL_CACHE`, `ENABLE_STATISTICS`, `ENABLE_ASSERTS`, `ENABLE_OVERRIDE`, `ENABLE_PRELOAD`, `DISABLE_UNMAP`, `ENABLE_UNLIMITED_CACHE`, `ENABLE_ADAPTIVE_THREAD_CACHE`, `RPMALLOC_CONFIGURABLE`, `RPMALLOC_FIRST_CLASS_HEAPS`. Core sizing constants include `SMALL_GRANULARITY`, `SMALL_CLASS_COUNT`, `MEDIUM_CLASS_COUNT`, `SPAN_HEADER_SIZE`, `DEFAULT_SPAN_MAP_COUNT`, `GLOBAL_CACHE_MULTIPLIER`.
- Core symbols/data model: `span_t` is the fundamental allocation/span header; `heap_t` owns thread-local free lists, partial/full spans, deferred frees, reserve spans, and caches; `size_class_t` describes block buckets; `global_cache_t` stores shared cached spans. Global state includes `_memory_config`, span/page sizing, `_memory_size_class[]`, `_memory_heaps[]`, `_memory_span_cache[]`, and TLS heap pointer `_memory_thread_heap`.
- Concurrency/integration: atomics are abstracted twice, via Windows `Interlocked*` or C11 `<stdatomic.h>`. Thread ownership is tracked with `get_thread_id()` and heap-local ownership checks; foreign-thread frees go through deferred lists (`free_list_deferred`, `span_free_deferred`). OS integration is via configurable callbacks or default `VirtualAlloc`/`mmap` + `VirtualFree`/`munmap`/`madvise`.
- Allocation pipeline: `_rpmalloc_allocate_*` dispatches by size; small/medium use size classes and per-span block freelists, large use multi-span allocations, huge bypass span sizing and map pages directly. `_rpmalloc_reallocate*` tries in-place reuse first, otherwise alloc/copy/free. `rpmalloc_initialize_config()` computes runtime page/span geometry, size classes, TLS/FLS setup, and optional huge-page support.
- Risks/study notes: this file is heavily invariant-driven; many branches depend on exact span flags, counts, and alignment math. Key areas to study are deferred free synchronization, subspan/master unmap protocol, reserve/global cache interaction, and the requirement that pointer masking with `_memory_span_mask` must always recover the owning span header.

## `sources/llvm-project/llvm/lib/Support/rpmalloc/rpmalloc.h`
- Purpose: public C API for the allocator plus portability/export attributes and optional first-class heap API.
- Important symbols: `rpmalloc_config_t` exposes custom `memory_map`/`memory_unmap`, error/map-fail callbacks, page/span sizing, huge-page toggle, and optional page naming; statistics structs are `rpmalloc_global_statistics_t` and `rpmalloc_thread_statistics_t`.
- Configuration surface: `RPMALLOC_CONFIGURABLE` enables runtime span/page sizing; `RPMALLOC_FIRST_CLASS_HEAPS` exposes heap-scoped allocation APIs; flags `RPMALLOC_NO_PRESERVE` and `RPMALLOC_GROW_OR_FAIL` affect aligned realloc semantics.
- API shape: initialization/finalization (`rpmalloc_initialize*`, `rpmalloc_finalize`, thread init/finalize), standard allocation entry points (`rpmalloc`, `rpfree`, `rpcalloc`, `rprealloc`, aligned variants), stats, usable-size query, and optional heap-specific calls like `rpmalloc_heap_alloc`.
- Dependencies/integration: plain C header with `extern "C"` guard; implementation details such as `heap_t` remain opaque except when first-class heaps are enabled.
- Risks/study notes: several comments encode ABI/semantic requirements not enforced by the type system, especially custom mapper alignment, alignment `< span_size`, and single-threaded use of heap APIs.

## `sources/llvm-project/llvm/lib/Support/rpmalloc/rpnew.h`
- Purpose: C++ operator `new`/`delete` shim redirecting global allocation to `rpmalloc`/`rpfree`, including aligned and sized forms when the language mode supports them.
- Important symbols: overrides for scalar/array `operator new`, `operator delete`, nothrow variants, C++14 sized delete, and C++17 aligned new/delete using `rpaligned_alloc`.
- Dependencies: includes `<new>` and `rpmalloc.h`; guarded by `#ifdef __cplusplus`.
- Integration role: this is the bridge used when consumers want C++ global allocation to ride on the rpmalloc backend instead of just calling the C API directly.
- Risks/study notes: definitions are in the header and marked `extern`, so inclusion strategy matters to avoid multiple-definition/linkage surprises. Aligned new relies on rpmalloc’s stricter alignment caveat from `rpmalloc.h`.

## `sources/llvm-project/llvm/lib/Support/xxhash.cpp`
- Purpose: LLVM-local implementation of xxHash XXH3 64-bit and 128-bit hashing, with scalar and ARM NEON long-input paths.
- Important symbols/constants: prime tables (`PRIME32_*`, `PRIME64_*`, `PRIME_MX*`), `kSecret`, short-length helpers (`XXH3_len_*`), vector/scalar accumulation (`XXH3_accumulate_512_*`, `XXH3_scrambleAcc_*`), and public entry points `llvm::xxh3_64bits` / `llvm::xxh3_128bits`.
- Dependencies: `llvm/Support/xxhash.h`, `Compiler.h` for attributes/branch hints, `Endian.h` for little-endian loads and `byteswap`; optional `<arm_neon.h>` when `LLVM_XXH_USE_NEON`.
- Integration role: provides deterministic fast hashing in LLVM Support without external library linkage. The public API dispatches strictly by input length into specialized routines, then to block/stripe accumulators for long inputs.
- Portability/configuration: selects NEON only on little-endian AArch64/ARM64 unless overridden. Wide multiply uses `__uint128_t`, MSVC intrinsics (`_umul128`, `__umulh`), or scalar fallbacks.
- Risks/study notes: correctness depends on exact constants and byte-order loads. The file intentionally preserves upstream algorithm structure for compatibility/stability; “last stripe” offsets, secret offsets, and mid-size loop bounds are high-value review points because small deviations silently change hashes.

## `sources/llvm-project/llvm/lib/Support/zOSLibFunctions.cpp`
- Purpose: z/OS-only compatibility implementations for libc functionality missing in z/OS Unix System Services.
- Important symbols: `signalName[]`, `strsignal(int)`, and `strnlen(const char *, size_t)`, all compiled only under `__MVS__`.
- Dependencies: `<stdio.h>`, `<string.h>`, `<sys/resource.h>`, `<sys/wait.h>`.
- Integration role: fills platform gaps so the rest of LLVM can use these common APIs on z/OS without scattering platform conditionals elsewhere.
- Risks/study notes: `strsignal` uses a static mutable buffer for unknown signals, so it is not thread-safe in that path. The indexed lookup assumes signal numbers map to the hardcoded table layout shown here.

## `sources/llvm-project/llvm/lib/TableGen/CMakeLists.txt`
- Purpose: declares the `LLVMTableGen` component library and enumerates its source set.
- Important configuration: `add_llvm_component_library(LLVMTableGen ...)` lists the compilation units, exposes headers from `${LLVM_MAIN_INCLUDE_DIR}/llvm/TableGen`, and links only against the `Support` LLVM component.
- Integration role: build-system manifest for the core TableGen library; adding/removing backend/parser files here changes what ships in the component.
- Study notes: this file establishes that the backend implementations in this manifest are part of a single library, not standalone tools.

## `sources/llvm-project/llvm/lib/TableGen/DetailedRecordsBackend.cpp`
- Purpose: implements a TableGen backend that emits a verbose human-readable dump of globals, classes, records, defm provenance, superclasses, fields, and allocation stats.
- Important symbols: `DetailedRecordsEmitter` with `run`, `printVariables`, `printClasses`, `printRecords`, `printAllocationStats`, and helpers for template args/superclasses/fields/defm sequences. Entry point is `llvm::EmitDetailedRecords`.
- Dependencies: `RecordKeeper`, `Record`, `RecordVal`, global `SrcMgr` from `llvm/TableGen/Error.h`, plus formatting/output support (`formatv`, `raw_ostream`).
- Integration role: one backend among several TableGen emitters; consumes parsed `RecordKeeper` state after parsing is complete.
- Risks/study notes: output relies on `Rec.getLoc().front()` and global `SrcMgr` formatting, so location ordering semantics matter. `printDefms` explicitly assumes `Rec.getLoc()` stores defm instantiation locations in reverse invocation order.

## `sources/llvm-project/llvm/lib/TableGen/Error.cpp`
- Purpose: central TableGen diagnostic helpers, global source manager state, error counting, and fatal-exit behavior.
- Important symbols: globals `llvm::SrcMgr` and `llvm::ErrorsPrinted`; helper `PrintMessage`; note/warning/error/fatal wrappers overloaded for plain text, `SMLoc`, `Record`, and `RecordVal`; utility routines `CheckAssert` and `dumpMessage`.
- Dependencies: `SourceMgr`, `WithColor`, `Signals`, `Record`/`RecordVal`, and `Init` subclasses like `IntInit`/`StringInit`.
- Integration role: all TableGen parsing/backends can report through these helpers; `ErrorsPrinted` is later consulted by `Main.cpp` to determine exit status and whether to keep output files.
- Risks/study notes: diagnostics are anchored in global mutable state, not passed context, which is why other code has to preserve/transfer `SrcMgr`. `fatal_exit()` runs interrupt handlers before `std::exit(1)`, so fatal diagnostics may trigger cleanup side effects.

## `sources/llvm-project/llvm/lib/TableGen/JSONBackend.cpp`
- Purpose: emits a machine-readable JSON representation of parsed TableGen defs/classes.
- Important symbols: `JSONEmitter`, especially `translateInit(const Init&)`, which maps concrete `Init` subclasses to JSON primitives/arrays and encodes more complex forms with a `"kind"` discriminator and `"printable"` fallback. Entry point is `llvm::EmitJSON`.
- Output structure: root object has `"!tablegen_json_version"`, one object per def keyed by record name, and `"!instanceof"` mapping class names to instance-name arrays. Per-def metadata includes `"!fields"`, `"!superclasses"`, `"!name"`, `"!anonymous"`, and `"!locs"`.
- Dependencies: LLVM JSON support, casting utilities, `RecordKeeper`/`RecordVal`, and global `SrcMgr` for location strings.
- Integration role: backend for tooling/automation that wants stable machine-readable TableGen output instead of textual dumps.
- Risks/study notes: only defs are serialized as top-level records; classes contribute indirectly through `"!instanceof"`. `translateInit` has special handling for `VarBitInit` only when its base is a `VarInit`; other non-concrete forms collapse to `"kind": "complex"`.

## `sources/llvm-project/llvm/lib/TableGen/Main.cpp`
- Purpose: top-level driver for TableGen execution: parse CLI flags, read input, parse records, invoke a backend, write outputs, and optionally emit depfiles/timing.
- Important configuration/flags: `-o`, `-d`, positional input, `-I`, `-D`, `-write-if-changed`, `-time-phases`, `-long-string-literals`, `-no-warn-on-unused-template-args`.
- Important symbols: `TableGenMain` overloads, `createDependencyFile`, `WriteOutput`, and `reportError`. `TableGenOutputFiles` supports a main file plus additional split outputs.
- Dependencies: `TGParser`, global `SrcMgr`/`ErrorsPrinted`, `MemoryBuffer`, filesystem/path utilities, virtual FS, `ToolOutputFile`, and `TGTimer`.
- Integration role: reusable library entry point for tblgen-like tools; it parses once into `RecordKeeper`, then either uses callback registration (`TableGen::Emitter::ApplyCallback`) or the passed `MainFn`.
- Risks/study notes: depfile emission intentionally happens even when output content is unchanged, to satisfy Ninja/CMake behavior. Output files are only `.keep()`’d if `ErrorsPrinted == 0`, so backends that report nonfatal errors still suppress file replacement.

## `sources/llvm-project/llvm/lib/TableGen/Parser.cpp`
- Purpose: adapter API exposing TableGen parsing as `TableGenParseFile(SourceMgr&, RecordKeeper&)`.
- Important symbols: `llvm::TableGenParseFile`, which temporarily moves buffers and settings from a caller-provided `SourceMgr` into the global `SrcMgr`, runs `TGParser`, then restores buffers back.
- Dependencies: `TGParser`, global `SrcMgr` from TableGen error handling, `RecordKeeper`, `MemoryBuffer`, and VFS support.
- Integration role: library-facing parse entry point for callers that already manage a `SourceMgr`, while preserving current TableGen diagnostic behavior that still depends on global state.
- Risks/study notes: the comment calls this a hack explicitly. The function’s correctness depends on faithfully copying include dirs, VFS, and diagnostic handlers into the global manager and then reclaiming buffers afterward; this global-state coupling is the main architectural constraint.
