## `sources/sysprof/src/libsysprof/sysprof-document-traceable.c`
- Purpose: defines `SysprofDocumentTraceable` as a `SysprofDocumentFrame` interface for frames that carry stack traces and thread identity.
- Key symbols: `G_DEFINE_INTERFACE`; interface properties `"stack-depth"` and `"thread-id"`; thin dispatchers `sysprof_document_traceable_get_stack_depth()`, `_get_stack_address()`, `_get_stack_addresses()`, `_get_thread_id()`.
- Dependencies/integration: depends on implementers providing vfuncs in `SysprofDocumentTraceableInterface`; used by higher-level document symbolization and callgraph code.
- Risks/study notes: wrappers assume interface methods are present; only `_get_stack_addresses()` validates `self`, so incomplete implementers can crash at runtime.

## `sources/sysprof/src/libsysprof/sysprof-document-traceable.h`
- Purpose: public interface declaration for trace-bearing document frames.
- Key symbols: `G_DECLARE_INTERFACE(SysprofDocumentTraceable, ...)`; vfunc table with `get_stack_depth`, `get_stack_address`, `get_stack_addresses`, `get_thread_id`; public accessors exported with `SYSPROF_AVAILABLE_IN_ALL`.
- Dependencies/integration: inherits from `SysprofDocumentFrame`; shared ABI boundary for samples/allocations or other stack-carrying frame types.
- Risks/study notes: `stack-depth` is `guint` but property range caps at `G_MAXUINT16`, matching capture format assumptions.

## `sources/sysprof/src/libsysprof/sysprof-document.c`
- Purpose: core capture-document loader, indexer, query surface, symbolization entrypoint, and async/save orchestration for Sysprof capture files.
- Key symbols/configuration: `SysprofDocument` stores mapped capture bytes, sorted `frames`, per-frame-type `EggBitset` indexes, process/mount/symbol tables, `SysprofCaptureFileHeader`, and `busy_count`; `MAX_STACK_DEPTH` caps UI-facing symbol listing; `swap_*()` helpers implement endianness handling.
- Dependencies/integration: heavily integrated with `GListModel`, `GMappedFile`, `libdex`, `EggBitset`, frame-specific document types, mount/process/symbolizer internals, capture ABI structs from `sysprof-capture.h`, and timsort for stable time ordering. It feeds callgraph generation, traceable listing, file reconstruction, process info, counters, marks, and serialized symbol caches.
- Risks/study notes: `sysprof_document_catalog_marks()` computes “median” from insertion order without sorting durations first; `sysprof_document_symbolize_traceable()` uses `g_alloca(sizeof * n_symbols)` so caller size directly affects stack usage; frame scan tolerates malformed input by truncating processing after warnings; `egg_bitset_add(self->pids, pid)` treats `pid` as unsigned index, so negative PIDs would be pathological; `sysprof_document_list_files()` iterates a hash table, so returned order is nondeterministic.

## `sources/sysprof/src/libsysprof/sysprof-document.h`
- Purpose: public API for querying a loaded capture document.
- Key symbols: constructors are internal elsewhere, but this header exports lookup/list APIs for files, processes, traceables, samples, marks, counters, symbolization, callgraph generation, symbol serialization, save, and busy state.
- Dependencies/integration: depends on public `SysprofDocumentFile`, `SysprofDocumentProcess`, `SysprofDocumentTraceable`, `SysprofCallgraph`, `SysprofSymbol`, `SysprofTimeSpan`, and `GListModel`.
- Risks/study notes: API shape emphasizes lazy list-model views and async operations; consumers should expect returned models/objects to be newly referenced and potentially expensive to materialize.

## `sources/sysprof/src/libsysprof/sysprof-elf-loader-private.h`
- Purpose: private loader API for resolving ELF images and associated debug info.
- Key symbols: `SysprofElfLoader` final type; properties/getters/setters for `debug_dirs` and `external_debug_dirs`; `sysprof_elf_loader_load()` with mount namespace, build-id, and inode matching inputs.
- Dependencies/integration: coupled to `SysprofElf` parser objects and `SysprofMountNamespace` path translation.
- Risks/study notes: private header signals this loader is an internal symbolization building block rather than stable API.

## `sources/sysprof/src/libsysprof/sysprof-elf-loader.c`
- Purpose: locates, mmaps, parses, caches, and annotates ELF binaries plus `.gnu_debuglink`/build-id companions.
- Key symbols/configuration: default debug dirs `"/usr/lib/debug"` and `"/app/lib/debug"`; path cache `self->cache`; container detection via `/.flatpak-info` and `/run/.containerenv`; helper flow `sysprof_elf_loader_load()` -> `get_file_and_inode()` -> `sysprof_elf_new()` -> `sysprof_elf_loader_annotate()`.
- Dependencies/integration: uses `SysprofMountNamespace` translation, `SysprofElf` matching/debug-link APIs, host-container path rewriting, and GLib boxed `G_TYPE_STRV` properties. `SysprofElfSymbolizer` delegates all ELF resolution through this loader.
- Risks/study notes: cache keys by translated path, including negative-cache `NULL` entries; correctness depends on `sysprof_elf_matches()` for build-id/inode filtering; debug-link search order is heuristic; container path remapping is explicitly environment-specific and may miss non-Flatpak/non-Podman setups.

## `sources/sysprof/src/libsysprof/sysprof-elf-private.h`
- Purpose: private object contract for parsed ELF binaries.
- Key symbols: constructors and queries for file, build-id, nick, debug link, symbol lookup by address, debug-link chaining, and inode/build-id matching.
- Dependencies/integration: consumed by ELF loader and ELF symbolizer only; hides parser implementation details.
- Risks/study notes: address lookup API returns demangled/copied strings and optional begin/end ranges, so callers own the returned symbol name.

## `sources/sysprof/src/libsysprof/sysprof-elf-symbolizer.c`
- Purpose: `SysprofSymbolizer` implementation that maps user-space addresses to ELF symbols using mmaps and mount namespaces.
- Key symbols: `sysprof_elf_symbolizer_symbolize()` resolves `SysprofDocumentMmap`, computes file-relative address, loads ELF via `SysprofElfLoader`, reads symbol/range, clamps to mapped region, and returns `_sysprof_symbol_new(...)`; loader-backed properties proxy `debug-dirs` and `external-debug-dirs`.
- Dependencies/integration: depends on document process info/address layouts, mmap document frames, ELF loader/parser stack, shared string interning, and the base symbolizer interface.
- Risks/study notes: intentionally ignores JIT addresses and non-user contexts; symbol ranges are sanitized because ELF ranges can exceed mapped intervals; no fallback symbol is emitted here, so higher layers must combine multiple symbolizers.

## `sources/sysprof/src/libsysprof/sysprof-elf-symbolizer.h`
- Purpose: public constructor/configuration API for ELF-backed symbolization.
- Key symbols: manual type macros, `sysprof_elf_symbolizer_new()`, and debug-dir accessors.
- Dependencies/integration: derives from public `SysprofSymbolizer`.
- Risks/study notes: API exposes directory configuration but not the loader itself, keeping cache/path-resolution internals private.

## `sources/sysprof/src/libsysprof/sysprof-elf.c`
- Purpose: wraps an `ElfParser` instance as a GObject with symbol lookup, debug-link chaining, build-id/inode checks, and nickname heuristics.
- Key symbols/configuration: large `nick_table[]` maps common library SONAMEs to short display names; `sysprof_elf_new()` records `file_inode` and `text_offset`; `sysprof_elf_get_symbol_at_address_internal()` prefers recursively resolved debug-link ELF before local symbols and demangles `_Z`/`_R` names.
- Dependencies/integration: built atop `elfparser.h`; used by loader and ELF symbolizer; debug-link relation is another `SysprofElf`.
- Risks/study notes: nickname inference only handles `.so`-style basenames in the hardcoded table; `sysprof_elf_matches()` permits inode mismatch when either side is zero, so callers rely on build-id for stronger identity.

## `sources/sysprof/src/libsysprof/sysprof-energy-usage.c`
- Purpose: tiny proxied instrument wrapper for RAPL/energy collection through sysprofd.
- Key symbols: `SysprofEnergyUsage` derives from `SysprofProxiedInstrument`; `sysprof_energy_usage_init()` sets `call_stop_first = TRUE`; constructor binds system bus name `org.gnome.Sysprof3` and object path `/org/gnome/Sysprof3/RAPL`.
- Dependencies/integration: depends on private proxied-instrument machinery to do actual D-Bus communication.
- Risks/study notes: nearly all behavior is inherited; correctness depends on remote object contract and stop-order semantics.

## `sources/sysprof/src/libsysprof/sysprof-energy-usage.h`
- Purpose: public type/constructor declaration for the energy-usage instrument.
- Key symbols: type macros and `sysprof_energy_usage_new()`.
- Dependencies/integration: returns `SysprofInstrument *`, so it plugs into generic instrument orchestration.
- Risks/study notes: header exposes no configuration surface; backend endpoint is fixed in the `.c` file.

## `sources/sysprof/src/libsysprof/sysprof-fd-private.h`
- Purpose: private boxed type for owning/duplicating raw Unix file descriptors.
- Key symbols: opaque `SysprofFD`; `sysprof_fd_peek()`, `_steal()`, `_dup()`, `_free()`; boxed `GType`.
- Dependencies/integration: lightweight utility for passing FDs through GObject/value APIs without exposing bare integers.
- Risks/study notes: ownership semantics are explicit but private; users must distinguish non-owning `peek` from ownership-transferring `steal`.

## `sources/sysprof/src/libsysprof/sysprof-fd.c`
- Purpose: implementation of the boxed FD wrapper.
- Key symbols: underlying representation is just heap-allocated `int`; `sysprof_fd_steal()` uses `g_steal_fd`; `sysprof_fd_dup()` duplicates via `dup()` and stores a copied integer; `G_DEFINE_BOXED_TYPE`.
- Dependencies/integration: requires POSIX `dup`/`close`; suitable for GLib boxed transport.
- Risks/study notes: `dup()` failure returns `NULL` only when original fd is `-1`; no explicit handling for `dup()` returning `-1` after a valid source fd, so callers may receive a boxed invalid fd if the system call fails.

## `sources/sysprof/src/libsysprof/sysprof-instrument-private.h`
- Purpose: private vtable and orchestration declarations for recording instruments.
- Key symbols: `SysprofInstrumentClass` virtuals for `list_required_policy`, `set_connection`, `prepare`, `record`, `augment`, `process_started`; helper fan-out functions `_sysprof_instruments_*`.
- Dependencies/integration: ties instruments to `SysprofRecording`, `GDBusConnection`, and `DexFuture`-based async execution.
- Risks/study notes: lifecycle is split into prepare/record/augment/process-started phases, which is the core extension contract for instrument implementations.

## `sources/sysprof/src/libsysprof/sysprof-instrument.c`
- Purpose: base implementation and multi-instrument orchestration for the recording pipeline.
- Key symbols: abstract `SysprofInstrument` type; default virtuals return successful `DexFuture`s; `_sysprof_instruments_acquire_policy()` deduplicates policy strings and optionally authorizes them with polkit; `_sysprof_instruments_prepare/record/augment/process_started()` aggregate futures with `dex_future_allv`.
- Dependencies/integration: central glue between instrument subclasses, `SysprofRecording`, `libdex`, system D-Bus, and optional polkit.
- Risks/study notes: `_sysprof_instrument_record()` asserts `G_IS_CANCELLABLE(cancellable)` rather than accepting `NULL`, so record implementations are called with a stricter contract than some public APIs suggest; policy dedup is O(n²) over strings but expected list size is probably small.

## `sources/sysprof/src/libsysprof/sysprof-instrument.h`
- Purpose: minimal public base type declaration for instruments.
- Key symbols: manual type macros and `sysprof_instrument_get_type()`.
- Dependencies/integration: subclasses expose concrete constructors elsewhere; header intentionally hides private virtual methods.
- Risks/study notes: public surface is intentionally narrow; almost all operational behavior is private/internal.

## `sources/sysprof/src/libsysprof/sysprof-jitmap-symbolizer.c`
- Purpose: symbolizer for synthetic JIT map addresses embedded in the capture.
- Key symbols: `Jitmap { address, name }`; async `prepare` loads all `SysprofDocumentJitmap` entries, interns names, sorts by address; `symbolize()` fast-paths by `(address & 0xFFFF) - 1` before falling back to `bsearch`.
- Dependencies/integration: depends on document jitmap frames, document string interning, timsort, and the base symbolizer API.
- Risks/study notes: fast-path assumes JIT addresses are monotonic low-numbered IDs under the `0xE...` encoding; fallback search preserves correctness, but the heuristic is tightly coupled to current jitmap address generation.

## `sources/sysprof/src/libsysprof/sysprof-jitmap-symbolizer.h`
- Purpose: public constructor for the jitmap symbolizer.
- Key symbols: type macros and `sysprof_jitmap_symbolizer_new()`.
- Dependencies/integration: returns generic `SysprofSymbolizer *`.
- Risks/study notes: no extra configuration; preparation must happen against a document before symbolization succeeds.

## `sources/sysprof/src/libsysprof/sysprof-journald-source.c`
- Purpose: custom `GSource` that watches `sd_journal` for appended entries and dispatches them through a callback.
- Key symbols: `SysprofJournaldSource` embeds `GSource`, `sd_journal*`, callback, and destroy notifier; `sysprof_journald_source_new()` opens journal, seeks to tail/current entry, obtains journal fd, and registers Unix-fd polling; dispatch runs `sd_journal_process()` and `sd_journal_next()`.
- Dependencies/integration: integrates GLib main loop with `systemd` journal APIs.
- Risks/study notes: source only reacts to appended entries, not historical replay; setup failure returns `NULL`; dispatch does not expose detailed journal errors, just keeps the source alive.

## `sources/sysprof/src/libsysprof/sysprof-journald-source.h`
- Purpose: public-ish constructor/type contract for the journald-backed `GSource`.
- Key symbols: callback typedef `SysprofJournaldSourceFunc` and `sysprof_journald_source_new()`.
- Dependencies/integration: callers receive a raw `GSource*` and must attach/manage it with the GLib main context.
- Risks/study notes: callback returns `gboolean`, so it controls continued dispatch in the usual `GSource` style.

## `sources/sysprof/src/libsysprof/sysprof-kallsyms-symbolizer.c`
- Purpose: kernel-address symbolizer backed by `/proc/kallsyms` or a caller-supplied stream.
- Key symbols: `KernelSymbol { address, name }`; async prepare parses lines, optionally Rust-demangles `_RN...`, deduplicates adjacent duplicate addresses, sorts, and computes `[low, high)` bounds; `symbolize()` binary-searches for containing symbol and falls back to `"In Kernel+0x..."`.
- Dependencies/integration: uses `GDataInputStream`, timsort, shared `SysprofStrings`, and the base symbolizer API; document lookup falls back to `sysprof_document_lookup_file("/proc/kallsyms")`.
- Risks/study notes: parser silently skips malformed lines; binary search correctness relies on the zero-terminated `GArray` allocation pattern; fallback symbols are explicitly marked `is_fallback = TRUE`.

## `sources/sysprof/src/libsysprof/sysprof-kallsyms-symbolizer.h`
- Purpose: public API for kernel symbolization.
- Key symbols: constructors `sysprof_kallsyms_symbolizer_new()` and `_new_for_symbols(GInputStream*)`.
- Dependencies/integration: allows either embedded capture file content or an external symbol stream from another machine.
- Risks/study notes: external-stream constructor is important for cross-machine analysis where `/proc/kallsyms` was not captured.

## `sources/sysprof/src/libsysprof/sysprof-leak-detector-private.h`
- Purpose: private declaration for leak-detection over allocation frames.
- Key symbols: `sysprof_leak_detector_detect(SysprofDocument*, EggBitset*)`.
- Dependencies/integration: consumes a document plus a chosen allocation subset and returns another `EggBitset`.
- Risks/study notes: intentionally private; leak policy is implementation-defined and based on allocation/free matching only.

## `sources/sysprof/src/libsysprof/sysprof-leak-detector.c`
- Purpose: detects leaked allocations by replaying allocation/free frames and retaining unmatched positive allocations in an RB tree keyed by address.
- Key symbols: `SysprofAllocNode`, `SysprofAllocs`, `RB_GENERATE_STATIC`; positive `size` inserts, non-positive `size` removes matching address; remaining nodes become leak positions in the output bitset.
- Dependencies/integration: uses document allocation/frame internals, `EggBitset`, capture frame array access, and BSD-style `tree.h` RB-tree macros.
- Risks/study notes: likely logic bug in frame reuse loop: after advancing `pos`, it updates `frame->frame` using the previously computed `ptr`, so subsequent iterations can read stale frame data; cleanup helper `sysprof_alloc_node_free()` only frees immediate children recursively by pointer capture, not a full tree walk, so it is not a robust tree destructor.

## `sources/sysprof/src/libsysprof/sysprof-linux-instrument-private.h`
- Purpose: private declaration for the Linux system-information instrument.
- Key symbols: final type `SysprofLinuxInstrument` and internal constructor `_sysprof_linux_instrument_new()`.
- Dependencies/integration: extends `SysprofInstrument`.
- Risks/study notes: private-only because it is orchestration infrastructure rather than a stable user-facing instrument.

## `sources/sysprof/src/libsysprof/sysprof-linux-instrument.c`
- Purpose: captures Linux process/mount/maps metadata into recordings, both at prepare time and when new processes start.
- Key symbols/configuration: required policy `"org.gnome.sysprof3.profile"`; `PROCESS_INFO_KEYS` asks for `pid,maps,mountinfo,cmdline,comm,cgroup`; `add_mmaps()` writes map frames; `populate_overlays()` infers Podman/Flatpak overlays from cgroup regexes; `add_process_info()` writes process records, mountinfo files, maps, and overlay metadata; `process_started` fetches `/proc/<pid>/mountinfo` and `/.flatpak-info` via sysprofd.
- Dependencies/integration: depends on `SysprofRecording`, capture writer APIs, `SysprofPodman`, maps parser, D-Bus service `org.gnome.Sysprof3`, helper fallback `helpers_get_process_info()`, and the instrument orchestration layer.
- Risks/study notes: `seen` is keyed only by PID, so PID reuse in long-lived sessions can suppress later process metadata; process-start filtering hardcodes service names to avoid feedback loops; container handling is heuristic and Fedora/Podman-centric per the in-code comment.

## `sources/sysprof/src/libsysprof/sysprof-malloc-tracing.c`
- Purpose: instrument that enables malloc tracing for spawned targets via `LD_PRELOAD`.
- Key symbols: `sysprof_malloc_tracing_prepare()` looks up the recording’s `SysprofSpawnable` and adds `PACKAGE_LIBDIR"/libsysprof-memory-" API_VERSION_S ".so"` to preload.
- Dependencies/integration: depends on spawnable-aware recordings and the separately built `libsysprof-memory` preload library.
- Risks/study notes: only affects spawned targets; attached/external processes are not instrumented by this code path.

## `sources/sysprof/src/libsysprof/sysprof-malloc-tracing.h`
- Purpose: public constructor/type declaration for malloc tracing.
- Key symbols: type macros and `sysprof_malloc_tracing_new()`.
- Dependencies/integration: plugs into generic instrument selection.
- Risks/study notes: no tunables are exposed here; all behavior is the preload side effect in the `.c` file.

## `sources/sysprof/src/libsysprof/sysprof-maps-parser-private.h`
- Purpose: private parser interface for `/proc/<pid>/maps`-style text.
- Key symbols: `SysprofMapsParser` wraps `LineReader`; init and `next()` return begin/end addresses, file offset, inode, and filename.
- Dependencies/integration: used by the Linux instrument when turning process maps into capture map frames.
- Risks/study notes: filename is heap-allocated output; parser is line-oriented, not stream-oriented.

## `sources/sysprof/src/libsysprof/sysprof-maps-parser.c`
- Purpose: regex-based implementation of `/proc/maps` parsing.
- Key symbols/configuration: lazily initialized `address_range_regex`; `sysprof_maps_parser_next()` extracts captures for range, offset, inode, and path, strips `" (deleted)"`, zeroes inode/offset for `"[vdso]"`, and returns one mapping at a time.
- Dependencies/integration: uses `LineReader` and GLib regex/match APIs; feeds `sysprof_capture_writer_add_map()`.
- Risks/study notes: parser only accepts mappings matching the exact regex shape, so unusual kernel formatting will be skipped; lazy global regex initialization is unsynchronized; the deleted-file suffix trimming uses pointer arithmetic that assumes the suffix is present when the `memcmp()` branch runs.

## `sources/sysprof/src/libsysprof/sysprof-mark-catalog-private.h`
- Purpose: private constructor for mark-catalog summary objects.
- Key symbols: `_sysprof_mark_catalog_new(group, name, items, min, max, avg, med)`.
- Dependencies/integration: constructed by `SysprofDocument` mark-catalog code from grouped mark bitsets.
- Risks/study notes: private because callers should consume `SysprofMarkCatalog` but not synthesize it directly.

## `sources/sysprof/src/libsysprof/sysprof-mark-catalog.c`
- Purpose: immutable summary object for a mark group/name plus its backing list model, exposed itself as a `GListModel`.
- Key symbols: stores `items`, `group`, `name`, and duration stats; `G_IMPLEMENT_INTERFACE(G_TYPE_LIST_MODEL, ...)` forwards list operations to `self->items`; getters expose min/max/average/median durations.
- Dependencies/integration: created by `sysprof_document_catalog_marks()` and consumable by list/flattening GTK models.
- Risks/study notes: “median” is whatever was passed in; this file does not compute or validate it; `dispose()` releases both metadata strings and the backing list model.

## `sources/sysprof/src/libsysprof/sysprof-mark-catalog.h`
- Purpose: public API for summarized mark catalogs.
- Key symbols: type declaration and getters for group/name/min/max/average/median duration.
- Dependencies/integration: returned from `sysprof_document_catalog_marks()`, often via `GListModel` consumers.
- Risks/study notes: public API exposes summary statistics but not mutation, matching its read-only construction pattern.

## `sources/sysprof/src/libsysprof/sysprof-memory-usage.c`
- Purpose: instrument that periodically samples `/proc/meminfo` and emits Sysprof counters for system memory statistics.
- Key symbols/configuration: `counter_names[]` defines 11 counters; `MemStat` overlays named fields with `SysprofCaptureCounterValue[11]`; `mem_stat_parse()` tokenizes meminfo keys and converts units; `sysprof_memory_usage_record_fiber()` defines counters, reads `/proc/meminfo`, and writes samples every 0.5s until cancellation.
- Dependencies/integration: depends on `SysprofRecording`, capture-writer counter APIs, `libdex` async I/O/timers/cancellation, and a class-level `keys` hash mapping meminfo field names to struct offsets.
- Risks/study notes: sampled fields are fixed to the keys table; parser silently ignores unknown lines; “Used” is synthesized as `total - avail`; correctness depends on `dex_aio_read()` semantics for rereading `/proc/meminfo` repeatedly.

## `sources/sysprof/src/libsysprof/sysprof-memory-usage.h`
- Purpose: public constructor/type declaration for the memory-usage instrument.
- Key symbols: type macros and `sysprof_memory_usage_new()`.
- Dependencies/integration: returns a generic `SysprofInstrument *`.
- Risks/study notes: configuration is hardcoded; counter names and sampling cadence come from the implementation, not the header.
