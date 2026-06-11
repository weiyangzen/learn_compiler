## `sources/sysprof/src/libsysprof/sysprof-symbol-cache-private.h`
- Private GObject declaration for `SysprofSymbolCache`, plus the internal cache API: `new`, `lookup`, `take`, and `populate_packed`.
- Depends on GLib/GObject and `sysprof-symbol.h`; the API is clearly meant for internal symbolization/storage paths, not public consumption.
- Study note: `populate_packed()` exposes the cache’s serialization role into packed symbol tables, so this header is the bridge between live symbol objects and capture-embedded symbol metadata.

## `sources/sysprof/src/libsysprof/sysprof-symbol-cache.c`
- Implements `SysprofSymbolCache` as an interval tree over symbol address ranges using the BSD-style `tree.h` red-black tree macros with subtree `max` augmentation.
- Important symbols: `_SysprofSymbolCacheNode { low, high, max, symbol }`, `sysprof_symbol_cache_take()`, `sysprof_symbol_cache_lookup()`, `sysprof_symbol_cache_populate_packed()`, and helper `get_string()` for deduplicated packed-string emission.
- Integration role: fast address-to-symbol lookup during symbolization and export of non-fallback symbols into `SysprofPackedSymbol` arrays.
- Risks/study notes: collisions are keyed only by `low`, so equal start addresses reject later inserts; lookup treats intervals as inclusive `[begin, end-1]`; node free logic is recursive, which is simple but can be worth noting for large trees.

## `sources/sysprof/src/libsysprof/sysprof-symbol-private.h`
- Private layout for `SysprofSymbol`, exposing cached hashes, ref-counted strings, address range, kind, and bitfields like `is_fallback` and `is_kernel_process`.
- Important helpers: `_sysprof_symbol_new()`, `_sysprof_symbol_copy()`, `_sysprof_symbol_equal()`, `_sysprof_symbol_is_context_switch()`, and `_sysprof_symbol_is_system_library()`.
- Risks/study notes: `_sysprof_symbol_equal()` has an intentional special case where differing hashes can still compare equal if either `binary_path` is `NULL`, which loosens identity for bundled/partial symbol sources.

## `sources/sysprof/src/libsysprof/sysprof-symbol.c`
- Concrete `SysprofSymbol` GObject implementation with readable properties for name, binary nick/path, kind, and computed tooltip text.
- Important behavior: `_sysprof_symbol_new()` normalizes empty path/nick to `NULL`, computes `simple_hash` from name plus optional nick, and expands `hash` with the basename of `binary_path`; `sniff_maybe_kernel_process()` heuristically tags process symbols that look kernel-owned.
- Integration role: shared symbol object used across callgraphs, symbol caches, and document symbolization output.
- Risks/study notes: `sysprof_symbol_dup_tooltip_text()` appends `binary_path` and `begin_address`, not symbol-relative offset; kernel-process detection is string-prefix heuristic only.

## `sources/sysprof/src/libsysprof/sysprof-symbol.h`
- Public API for `SysprofSymbol` and `SysprofSymbolKind`, with exported getters, hashing/equality, and tooltip duplication.
- Important configuration surface: public enum values include root/process/thread/context-switch/user/kernel/unwindable; `SYSPROF_AVAILABLE_IN_ALL` marks ABI-exported surface.
- Study note: this is the stable library boundary, while construction and internal flags remain private in `sysprof-symbol-private.h`.

## `sources/sysprof/src/libsysprof/sysprof-symbolizer-private.h`
- Private base-class contract for symbolizers: `setup`, async `prepare`, `prepare_finish`, and synchronous `symbolize`.
- Depends on document loader/document/process/address-layout/mount namespace/string intern tables plus public `sysprof-symbolizer.h` and `sysprof-symbol.h`.
- Integration role: central vtable used by concrete symbolizer backends and orchestration layers like multi-symbolizer/document loader.

## `sources/sysprof/src/libsysprof/sysprof-symbolizer.c`
- Implements the abstract `SysprofSymbolizer` type and thin wrappers that dispatch to class virtuals.
- Default behavior only supplies no-op async preparation via `GTask`; `symbolize` has no fallback here and expects subclasses to provide it.
- Risks/study notes: `_sysprof_symbolizer_symbolize()` performs no defensive `NULL` vfunc check, so subclasses must populate `symbolize` or callers will dereference a missing method.

## `sources/sysprof/src/libsysprof/sysprof-symbolizer.h`
- Minimal public abstract-type header for `SysprofSymbolizer`, exposing only type macros and `get_type()`.
- ABI surface is intentionally narrow; construction and method dispatch stay private, limiting public subclassing surface.
- Study note: `G_DEFINE_AUTOPTR_CLEANUP_FUNC` makes it convenient in internal/tests code without exposing operational API here.

## `sources/sysprof/src/libsysprof/sysprof-symbols-bundle.c`
- Implements a `SysprofInstrument` that post-processes a recording by loading it back through a document loader, symbolizing it, serializing symbol data, and attaching it as `__symbols__`.
- Important flow: duplicate recording FD, create loader, assemble `SysprofMultiSymbolizer` with ELF and optional debuginfod symbolizers, load document, call `_sysprof_document_serialize_symbols()`, then `_sysprof_recording_add_file_data()`.
- Integration role: converts runtime symbol resolution into embedded capture assets so later viewers can use bundled symbols offline.
- Risks/study notes: augmentation is asynchronous via `dex_scheduler_spawn`; debuginfod creation failures are downgraded to warnings; embedded file path/key is hard-coded.

## `sources/sysprof/src/libsysprof/sysprof-symbols-bundle.h`
- Public instrument header for the symbol-bundling feature with constructor plus `enable-debuginfod` getter/setter.
- ABI notes: constructor is available in all versions, but debuginfod controls are marked `SYSPROF_AVAILABLE_IN_48`.
- Study note: the public type is opaque; actual bundling work is entirely in the instrument lifecycle.

## `sources/sysprof/src/libsysprof/sysprof-system-logs.c`
- Implements a `SysprofInstrument` that records journald messages into the capture when `HAVE_LIBSYSTEMD` is enabled.
- Important pieces: `journal_get_data()`, `sysprof_system_logs_callback()` mapping journal priorities to GLib log levels, and `sysprof_system_logs_record()` attaching a `sysprof_journald_source`.
- Integration role: streams system logs into the recording via `sysprof_capture_writer_add_log()`.
- Risks/study notes: unsupported platforms degrade to a diagnostic instead of failure; time conversion uses `monotonic_usec * 1000` to produce nanoseconds.

## `sources/sysprof/src/libsysprof/sysprof-system-logs.h`
- Public opaque instrument type for system-log collection with only `new()` and type declarations.
- Study note: feature availability is effectively runtime/build-time gated by the `.c` file’s `HAVE_LIBSYSTEMD` handling, not by API shape.

## `sources/sysprof/src/libsysprof/sysprof-thread-info.c`
- Implements a small GObject wrapper for thread metadata: owning `SysprofDocumentProcess`, thread id, and derived “main thread” status.
- Important properties: `process` and `thread-id` are construct-only; `is-main-thread` is computed by comparing the TID to the process frame PID.
- Integration role: document/process inspection API for UI and test tools.
- Risks/study notes: “main thread” is Linux-model specific and derived from PID/TID equality.

## `sources/sysprof/src/libsysprof/sysprof-thread-info.h`
- Public opaque API for thread metadata with getters for process, thread id, and main-thread predicate.
- Depends on `sysprof-document-process.h`, tying thread info to parsed capture processes.
- Study note: there is no public constructor, so instances are document-derived objects only.

## `sources/sysprof/src/libsysprof/sysprof-time-span.c`
- Registers `SysprofTimeSpan` as a boxed type and implements shallow copy/free.
- Important symbols: `G_DEFINE_BOXED_TYPE`, `sysprof_time_span_copy()`, `sysprof_time_span_free()`.
- Study note: the type is POD-like, so copy is simple `g_memdup2()` with no deep ownership.

## `sources/sysprof/src/libsysprof/sysprof-time-span.h`
- Public value type representing `[begin_nsec, end_nsec]` with several inline helpers for duration, normalization, ordering, clamping, formatting, and equality.
- Important configuration: hides inline helpers from GObject introspection via `#ifndef __GI_SCANNER__`; depends on `sysprof-capture.h` for time constants like `SYSPROF_NSEC_PER_SEC`.
- Risks/study notes: `sysprof_time_span_normalize()` divides by allowed duration without guarding against zero-length `allowed`; formatting uses microseconds/milliseconds/seconds thresholds only.

## `sources/sysprof/src/libsysprof/sysprof-tracefd-consumer.c`
- Implements an instrument that consumes an existing trace FD by rewinding it, creating a capture reader, and concatenating its contents into the current recording.
- Important symbols: `trace_fd` ownership in the object, `sysprof_tracefd_consumer_augment()`, and cleanup via `g_clear_fd()`.
- Integration role: imports auxiliary trace streams produced by spawned subprocesses or other tracing hooks.
- Risks/study notes: if the FD is invalid or unreadable the augment path silently becomes a no-op beyond returning success.

## `sources/sysprof/src/libsysprof/sysprof-tracefd-consumer.h`
- Public opaque instrument type with constructor `sysprof_tracefd_consumer_new(int trace_fd)`.
- API contract explicitly transfers FD ownership to the instrument.
- Study note: this is an ABI-facing hook for feeding extra capture streams into profiling sessions.

## `sources/sysprof/src/libsysprof/sysprof-tracer.c`
- Instrument that enables function tracing for spawned programs compiled with `-finstrument-functions` by injecting an `LD_PRELOAD` tracer library.
- Important path: `sysprof_tracer_prepare()` checks for a `SysprofSpawnable` and adds `PACKAGE_LIBDIR"/libsysprof-tracer-" API_VERSION_S ".so"`.
- Integration role: complements sampler-based profiling with explicit entry/exit instrumentation.
- Risks/study notes: only works for spawned targets; otherwise it emits a diagnostic and tracing is unavailable.

## `sources/sysprof/src/libsysprof/sysprof-tracer.h`
- Public opaque instrument type for tracer integration, exposing only `new()` and type macros.
- Study note: all behavioral details live in prepare-time preload injection, not public API.

## `sources/sysprof/src/libsysprof/sysprof-user-sampler.c`
- Large `SysprofInstrument` implementing per-CPU user-space stack sampling via perf events, a system D-Bus service (`org.gnome.Sysprof3`), and an unwinder service.
- Important symbols/configuration: `SYSPROF_ARCH_PREFERRED_REGS`, `N_WAKEUP_EVENTS`, `_perf_event_open()` fallback sequence (mmap2 off, then software clock), async fibers for prepare/record, `eventfd`, pipe-based capture FD pair, and per-CPU `perf_fds`.
- Integration role: prepares perf streams and unwinder plumbing, then records by attaching `sysprof_muxer_source` and toggling perf IOCTL enable/disable around the capture lifetime.
- Risks/study notes: heavily Linux- and privilege-dependent; failure paths usually emit recording diagnostics instead of hard failing; sampler requires page-size-aligned `stack_size`; correctness depends on external D-Bus unwinder/service contracts.

## `sources/sysprof/src/libsysprof/sysprof-user-sampler.h`
- Public opaque instrument type for the user sampler with `sysprof_user_sampler_new(guint stack_size)`.
- ABI note: feature is marked `SYSPROF_AVAILABLE_IN_48`.
- Study note: constructor preconditions are strict in the implementation: positive stack size and page-size alignment.

## `sources/sysprof/src/libsysprof/sysprof-util-private.h`
- Private utility declaration for asynchronously fetching bytes from a proc-style file path, optionally through a D-Bus service.
- Depends on `libdex` futures and `GDBusConnection`.
- Study note: narrow helper, likely shared by internals that need privileged or namespace-aware `/proc` reads.

## `sources/sysprof/src/libsysprof/sysprof-util.c`
- Implements `sysprof_get_proc_file_bytes()`, returning a `DexFuture` containing `GBytes`.
- Important behavior: local mode uses `dex_file_load_contents_bytes()`, remote mode calls `org.gnome.Sysprof3.Service.GetProcFile` and wraps returned `GVariant` bytes into a `GBytes` with custom lifetime management.
- Risks/study notes: remote path assumes returned data is NUL-terminated and uses `strlen(contents)`, so it is suited to text proc files rather than arbitrary binary data.

## `sources/sysprof/src/libsysprof/sysprof.h`
- Umbrella public header for the library, re-exporting the full public API under `SYSPROF_INSIDE`.
- Integration role: main include for applications/tests; collects instruments, document types, symbolizers, capture-analysis helpers, and utility types.
- Study note: header composition also reflects the public ABI surface for the `libsysprof` build.

## `sources/sysprof/src/libsysprof/tests/meson.build`
- Meson test harness for `libsysprof` utilities/tests, with debug-friendly environment variables and assertion-enabling compiler flags.
- Important configuration: many tests are present but marked `skip: true`; only `test-strings` and `test-symbol-cache` are active in this manifest snapshot.
- Study note: tests link against `libsysprof_static_dep` and `liblinereader_static_dep`, showing the suite mixes library-level assertions with small CLI utilities.

## `sources/sysprof/src/libsysprof/tests/ninja-to-marks.c`
- CLI utility that converts `ninja` log files into a Sysprof capture containing marks.
- Important flow: reads tab-separated ninja log lines, converts millisecond-ish values into nanoseconds, writes marks with group `"ninja"`, and fixes capture time range via `_sysprof_capture_writer_set_time_range()`.
- Risks/study notes: ignores malformed lines and comment lines; output file is hard-coded as `ninja.log.syscap`.

## `sources/sysprof/src/libsysprof/tests/read-build-id.c`
- Simple ELF inspection CLI around `elfparser.h`.
- Important symbols: `elf_parser_new()`, `elf_parser_get_build_id()`, `elf_parser_get_debug_link()`, and CRC output.
- Study note: useful as a binary-tooling sanity check for ELF metadata resolution paths.

## `sources/sysprof/src/libsysprof/tests/test-allocs-by-func.c`
- Analysis utility that builds a callgraph over allocation records and aggregates total allocated bytes per symbol.
- Important logic: custom `Augment { total_allocs }`, `augment_cb()` walks parent chain to accumulate sizes, and `callgraph_cb()` sorts summary symbols descending by aggregate bytes.
- Integration role: exercises async callgraph generation and symbol-backed summaries over allocation frames.

## `sources/sysprof/src/libsysprof/tests/test-callgraph.c`
- CLI for generating and optionally summarizing callgraphs from sample frames, with optional external kallsyms input and thread inclusion.
- Important symbols/configuration: `SYSPROF_CALLGRAPH_FLAGS_INCLUDE_THREADS`, `SYSPROF_CALLGRAPH_FLAGS_CATEGORIZE_FRAMES`, composite symbolizer stack (kallsyms + ELF + jitmap), and per-node `Augment { total }`.
- Study note: demonstrates canonical document-loader/symbolizer/callgraph flow and category-summary APIs.

## `sources/sysprof/src/libsysprof/tests/test-capture-model.c`
- Exhaustive capture-frame dumper that loads a document with `sysprof_no_symbolizer_get()` and prints frame-specific fields for many document types.
- Important integration coverage: logs, marks, processes, metadata, file chunks, fork, overlays, mmaps, jitmaps, D-Bus messages, counter defs/sets, allocations, and generic traceable stack depth.
- Study note: strong source of “what data shapes exist in the capture model” without invoking symbol resolution.

## `sources/sysprof/src/libsysprof/tests/test-cplusplus.cpp`
- Tiny C++ linkage/headers compatibility test.
- Important assertion: `sysprof_callgraph_flags_get_type()` is callable from C++, implying public headers are C++-safe.
- Study note: this is ABI/header hygiene, not feature coverage.

## `sources/sysprof/src/libsysprof/tests/test-elf-loader.c`
- CLI that loads a capture, iterates process memory maps, and tries resolving them through `SysprofElfLoader`.
- Important dependencies: private `sysprof-document-process-private.h` and `sysprof-elf-loader-private.h`, plus mount namespace/build-id/inode data from document mmaps.
- Study note: explicitly exercises ELF resolution in the context of process mount namespaces and mapped files.

## `sources/sysprof/src/libsysprof/tests/test-leak-detector.c`
- Leak-analysis CLI that detects leaked allocations, builds a filtered record model, and renders a categorized callgraph over those allocations.
- Important flow: `_sysprof_document_get_allocations()`, `sysprof_leak_detector_detect()`, `_sysprof_document_bitset_index_new()`, and per-node byte aggregation in `Augment`.
- Risks/study notes: depends on private leak-detector and bitset-index internals; useful for studying how allocation records are transformed into higher-level analyses.

## `sources/sysprof/src/libsysprof/tests/test-list-address-layout.c`
- CLI that prints memory maps for a chosen PID from a capture.
- Important logic: loads unsymbolized document, finds matching `SysprofDocumentProcess`, iterates `sysprof_document_process_list_memory_maps()`.
- Study note: direct inspection tool for address-layout reconstruction.

## `sources/sysprof/src/libsysprof/tests/test-list-counters.c`
- CLI that lists counters in a capture and optionally prints every recorded value.
- Important API coverage: `SysprofDocumentCounter` metadata plus typed accessors for `int64` and `double` counter values.
- Study note: good reference for counter-model consumer code and typed value decoding.

## `sources/sysprof/src/libsysprof/tests/test-list-cpu.c`
- Minimal CLI that lists CPU info objects from a capture.
- Important API usage: `sysprof_document_list_cpu_info()`, `sysprof_cpu_info_get_id()`, `sysprof_cpu_info_get_model_name()`.
- Study note: demonstrates CPU metadata lives as a model, not just embedded strings.

## `sources/sysprof/src/libsysprof/tests/test-list-files.c`
- CLI that lists embedded file paths stored in a capture.
- Important integration: `sysprof_document_list_files()` and `SysprofDocumentFile` path retrieval.
- Study note: ties into features like symbol bundles or subprocess-output instruments that inject files.

## `sources/sysprof/src/libsysprof/tests/test-list-functions-by-weight.c`
- Callgraph-based utility that scores symbols by occurrence “weight” while avoiding double-counting repeated symbols along a single ancestry path.
- Important logic: `seen_symbol()` checks `summary` identity in ancestor chain; `augment_cb()` increments summary augments for unique ancestors.
- Study note: illustrates one way Sysprof’s callgraph summary nodes can support custom aggregation semantics beyond raw sample counts.

## `sources/sysprof/src/libsysprof/tests/test-list-jitmap.c`
- CLI that prints JIT address-to-name mappings embedded in capture jitmap frames.
- Important APIs: `sysprof_document_list_jitmaps()`, `sysprof_document_jitmap_get_size()`, `sysprof_document_jitmap_get_mapping()`.
- Study note: straightforward reference for consumers of runtime-generated symbol maps.

## `sources/sysprof/src/libsysprof/tests/test-list-overlays.c`
- CLI that inspects process mounts and prints overlay filesystem details, optionally filtered by PID.
- Important API usage: `sysprof_document_process_list_mounts()`, `sysprof_mount_get_superblock_option()` for `lowerdir`, `upperdir`, `workdir`.
- Study note: useful for container/filesystem namespace analysis tied to symbol resolution and path remapping.

## `sources/sysprof/src/libsysprof/tests/test-list-processes.c`
- CLI that prints process summaries plus address layout, mount table, and thread list for each capture process.
- Important integrations: `SysprofDocumentProcess`, `SysprofMount`, and `SysprofThreadInfo` all in one traversal.
- Study note: best single-file example here for the document-level process inspection APIs.

## `sources/sysprof/src/libsysprof/tests/test-maps-parser.c`
- Simple parser exerciser for `sysprof-maps-parser-private.h`.
- Important behavior: loads a maps file, iterates parser output, and prints begin/end/offset/inode/file tuples.
- Study note: targeted binary/runtime tooling test for `/proc/<pid>/maps` parsing.

## `sources/sysprof/src/libsysprof/tests/test-mark-catalog.c`
- CLI that catalogs marks by group/name from a capture.
- Important API: `sysprof_document_catalog_marks()` producing grouped models of `SysprofMarkCatalog`.
- Study note: shows marks can be consumed as higher-level grouped metadata, not only as raw frames.

## `sources/sysprof/src/libsysprof/tests/test-print-file.c`
- CLI that looks up an embedded capture file by path and writes its raw bytes to stdout.
- Important APIs: `sysprof_document_lookup_file()` and `sysprof_document_file_dup_bytes()`.
- Risks/study notes: writes raw bytes directly; no text/binary distinction and no partial streaming.

## `sources/sysprof/src/libsysprof/tests/test-profiler.c`
- End-to-end profiling CLI that assembles a `SysprofProfiler`, adds many instruments, optionally configures a spawned subprocess, and records until interrupted.
- Important configuration: options for memory tracing, tracer vs sampler, D-Bus monitors, GNOME Shell proxying, symbol bundling, power profile, GJS trace FD export, and subprocess-output capture of `/proc/zoneinfo`.
- Integration role: broadest orchestration example in the manifest, covering writer creation, async record lifecycle, diagnostics monitoring, signal-driven stop, and trace-FD consumption.
- Risks/study notes: mixes many optional features and external dependencies; `bundle_symbols` is declared as `gboolean` but option type is `G_OPTION_ARG_STRING`, which is suspicious from a source-review perspective.

## `sources/sysprof/src/libsysprof/tests/test-strings.c`
- Minimal GLib test for the internal `SysprofStrings` intern table.
- Important behavior: repeated `sysprof_strings_get()` calls with same text are exercised under `g_ref_string_release()` ownership discipline.
- Study note: active in Meson, so this is one of the few tests expected to run in CI from this manifest slice.

## `sources/sysprof/src/libsysprof/tests/test-symbol-cache.c`
- Focused GLib test suite for `SysprofSymbolCache`, covering interval lookup correctness, JIT-like dense single-address entries, and duplicate insertion/collision behavior.
- Important helpers: local `create_symbol()`, randomized insertion ordering, and explicit edge-case assertions at `begin-1`, `begin`, `end`, `end-1`, midpoint.
- Study note: best executable spec for how the interval tree interprets half-open symbol ranges and duplicate starts.

## `sources/sysprof/src/libsysprof/tests/test-symbolize.c`
- CLI for end-to-end document symbolization over traceable frames, with switches for bundled symbols, debug dirs, kallsyms source, debuginfod, and silent mode.
- Important setup: builds `SysprofMultiSymbolizer` from bundled/kallsyms/ELF/jitmap and optional debuginfod backends, then prints per-frame stack addresses and resolved symbol metadata.
- Study note: practical map of the public symbolization pipeline from loader configuration to `sysprof_document_symbolize_traceable()` output.

## `sources/sysprof/src/libsysprof/tests/top-offenders.c`
- CLI that builds a callgraph from filtered sample frames and prints top-N leaf stack paths by hit count.
- Important logic: `filter_samples()` by PID/TID, `collect_leaf_nodes()` copies root-to-leaf paths, and `augment_cb()` propagates hit counts up the ancestry chain.
- Risks/study notes: path collection skips frames with missing symbol names, which can alter displayed stack depth; comments acknowledge the filtering approach is not optimized.

## `sources/sysprof/src/libsysprof/timsort/gtktimsort-impl.c`
- Template implementation body for GtkTimSort, parameterized by `WIDTH` and optional `NAME`, providing run detection, binary insertion extension, galloping searches, merge logic, and incremental stepping.
- Important algorithms: `prepare_run()`, `binary_sort()`, `gallop_left/right()`, `merge_lo/merge_hi()`, `merge_collapse()`, and `merge_force_collapse()`; uses byte-wise pointer math/macros for specialization.
- Integration role: included multiple times from `gtktimsort.c` to generate fast paths for element sizes 4/8/16 and a generic fallback.
- Risks/study notes: correctness depends on strict comparator contract; code explicitly cites fixes for TimSort invariant bugs and can emit `g_critical()` if comparison ordering is inconsistent.

## `sources/sysprof/src/libsysprof/timsort/gtktimsort.c`
- Front-end/state-management layer for incremental TimSort, including initialization, temp-buffer growth, progress estimation, pending-run bookkeeping, and dispatch to specialized step functions.
- Important configuration: `MIN_MERGE`, `MIN_GALLOP`, `compute_min_run()`, `gtk_tim_sort_set_max_merge_size()`, `gtk_tim_sort_get_runs()/set_runs()`, and compile-time inclusion of `gtktimsort-impl.c`.
- Integration role: reusable stable sort implementation with both one-shot `gtk_tim_sort()` and stepwise/incremental APIs.
- Study note: `max_merge_size` is a deliberate cooperative-scheduling knob, useful where large merges would block a main loop.

## `sources/sysprof/src/libsysprof/timsort/gtktimsortprivate.h`
- Private header declaring `GtkTimSort`, `GtkTimSortRun`, pending-run stack capacity, and the incremental sort API.
- Important state: element size, comparator/data, current base/remaining size, merge tuning, temp storage, and fixed-size run stack of `GTK_TIM_SORT_MAX_PENDING`.
- Study note: comments document the stack-capacity rationale and are relevant to algorithmic safety for very large arrays.

## `sources/sysprof/src/meson.build`
- Source-tree Meson entry point controlling which subprojects/subdirs are built based on options like `need_libsysprof`, `sysprofd`, `gtk`, and `tools`.
- Important configuration: derives version variables, header install subdir, `pkglibexecdir`, and conditionally builds `libsysprof`, preload libs, bundled daemons, UI, and CLI tools.
- Study note: this is the high-level build graph for the provided subset; option gates are significant when reasoning about feature availability.

## `sources/sysprof/src/preload/backtrace-helper.h`
- Inline helper for preload collectors that initializes libunwind caching and captures stack traces into Sysprof allocation records.
- Important ABI/tooling detail: on 64-bit builds it intentionally writes two discarded frames before the supplied address array to avoid extra copying, guarded by a static assert on `SysprofCaptureAllocation` layout.
- Risks/study notes: tightly coupled to `SysprofCaptureAllocation` binary layout and libunwind behavior; the 32-bit path falls back to an explicit temporary buffer and skip count.

## `sources/sysprof/src/preload/gconstructor.h`
- Portability macros for constructor/destructor support across GCC, MSVC, and SunPro compilers.
- Important configuration surface: `G_HAS_CONSTRUCTORS`, pragma-requiring variants, and wrapper generation for MSVC CRT section registration.
- Integration role: lets preload collectors self-initialize on library load without manual entry points.
- Study note: if none of the compiler branches match, constructors are unsupported and dependent code must handle that separately.

## `sources/sysprof/src/preload/meson.build`
- Meson rules for building the preload shared libraries used by profiling/tracing injection.
- Important outputs: `sysprof-memory-<api>`, `sysprof-speedtrack-<api>`, and `sysprof-tracer-<api>`; dependencies include GLib, `libsysprof-capture`, `libunwind`, and optional `libdl`.
- Study note: these artifacts are installed shared libraries and are the runtime pieces later injected via `LD_PRELOAD`.

## `sources/sysprof/src/preload/sysprof-memory-collector.c`
- `LD_PRELOAD` malloc-family interposer that records allocations/frees into Sysprof’s collector with libunwind backtraces.
- Important mechanisms: constructor-based init (`collector_init_ctor()`), early scratch allocator to survive `dlsym()`/startup reentrancy, `hook_memtable()` resolving real libc allocators, and wrappers for `malloc/calloc/realloc/free/aligned_alloc/posix_memalign/memalign`.
- Integration role: backend for memory profiling instruments by turning live allocator calls into capture allocation events through `sysprof_collector_allocate()`.
- Risks/study notes: `calloc()` tracking records only `size`, not `nmemb * size`, which looks inconsistent with actual allocated bytes; `free()` deliberately ignores scratch-buffer pointers; `unsetenv("LD_PRELOAD")` prevents recursive injection into children but is also a behavior-changing side effect.
