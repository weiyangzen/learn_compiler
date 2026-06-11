## `sources/sysprof/src/libsysprof-capture/tests/test-capture.c`
- Purpose: broad end-to-end regression test for `libsysprof-capture` writer/reader behavior across most frame types, file persistence, reset/skip, splicing, and `save_as()`.
- Important symbols/config: `test_reader_basic()` exercises maps, build-id maps, timestamps, exits, processes, forks, counter define/set chunking, jitmaps, samples, raw file chunks, overlays, allocation events, and equality of saved capture files; `copy_into()` validates `SysprofCaptureJitmapIter`.
- Dependencies/integration: uses `sysprof-capture.h`, private capture/platform helpers, GLib test APIs, temp on-disk `.syscap` files, `sysprof_memfd_create()`, and environment-provided `G_TEST_SRCDIR` for stable file-content tests.
- Risks/study notes: strong coverage of wire-format sequencing assumptions; notable ABI checks include build-id map string packing, counter-set chunk packing (`8 per chunk` comment), JIT address mark semantics, and raw sample stack preservation.

## `sources/sysprof/src/libsysprof-capture/tests/test-collector.c`
- Purpose: verifies `sysprof_collector_is_active()` recognizes control-FD mode without requesting a mapped ring.
- Important symbols/config: `SYSPROF_CONTROL_FD` env var drives behavior; test asserts peer socket has no pending data via `poll()`.
- Dependencies/integration: Unix-only path using `socketpair()`, `poll()`, and GLib test framework; non-Unix builds skip.
- Risks/study notes: this is a protocol-side effect test, not a data-path test; if collector implementation ever starts proactive negotiation on activation, this test will fail.

## `sources/sysprof/src/libsysprof-capture/tests/test-cplusplus.cpp`
- Purpose: minimal C++ compatibility smoke test for the public capture header.
- Important symbols/config: only asserts `sysprof_getpagesize() > 0`; uses `assert.h`, not GLib tests.
- Dependencies/integration: validates public header can be included from C++ translation units without linkage/type issues.
- Risks/study notes: very narrow coverage; it confirms header hygiene, not API usability from C++ beyond a trivial call.

## `sources/sysprof/src/libsysprof-capture/tests/test-mapped-ring-buffer.c`
- Purpose: validates allocation/drain semantics, read-write mode, reserve allocation, and threaded producer/consumer behavior for `MappedRingBuffer`.
- Important symbols/config: `drain_count_cb()` and `drain_nth_cb()` validate framing/ordering; threaded test uses 100000 messages with a `done` sentinel.
- Dependencies/integration: directly targets `mapped-ring-buffer.h` and GLib threads; reader/writer split is built around sharing the reader-created FD.
- Risks/study notes: the `for` loop after the `1000000` test writes through `ptr` without a fresh `mapped_ring_buffer_allocate()` call, which looks like a test bug or at least suspicious stale-pointer reuse.

## `sources/sysprof/src/libsysprof/libsysprof.gresource.xml`
- Purpose: declares the `libsysprof` compiled resource bundle.
- Important symbols/config: installs `categories.txt` at resource path `/org/gnome/libsysprof/categories.txt`.
- Dependencies/integration: consumed by `gnome.compile_resources()` in Meson and loaded at runtime by `sysprof-categories.c`.
- Risks/study notes: resource path is effectively ABI for internal category lookup; mismatches break categorization silently.

## `sources/sysprof/src/libsysprof/mapped-ring-buffer-source-private.h`
- Purpose: private bridge API exposing GLib `GSource` creation for `MappedRingBuffer`.
- Important symbols/config: `mapped_ring_buffer_create_source()` and `_full()` attach a drain callback to the main loop; autoptr cleanup is defined for `MappedRingBuffer`.
- Dependencies/integration: private-only header for `mapped-ring-buffer-source.c` and Unix control-FD recording.
- Risks/study notes: source ID return values are later used for explicit `g_source_remove()`, so callers own lifecycle discipline.

## `sources/sysprof/src/libsysprof/mapped-ring-buffer-source.c`
- Purpose: implements a custom `GSource` that drains a `MappedRingBuffer` when data is available.
- Important symbols/config: `MappedRingSource` stores buffer ref, callback, user data, and destroy notify; `prepare()` uses a 5ms timeout fallback; `finalize()` does one final drain before cleanup.
- Dependencies/integration: depends on `mapped_ring_buffer_is_empty()`/`drain()` and GLib main-context APIs; used by control-FD ring ingestion.
- Risks/study notes: `dispatch()` ignores the generic `callback`/`user_data` parameters and always uses stored callback state; `finalize()` draining during teardown is useful for loss reduction but can surprise callers if callbacks have side effects.

## `sources/sysprof/src/libsysprof/meson.build`
- Purpose: build definition for `libsysprof`, including public/private source partitioning, resources, enums, GIR, pkg-config, and optional feature sources.
- Important symbols/config: `libsysprof_public_sources`, `libsysprof_private_sources`, `libsysprof_resources`, `libsysprof_deps`; optional inclusions keyed on `debuginfod`, `polkit`, `systemd`, and `linux`.
- Dependencies/integration: generates GDBus IPC code, enum headers, compiled resources, static/shared libraries, installs public headers, exposes Meson dependency override, and conditionally enters `tests/`.
- Risks/study notes: source list ordering defines library composition; private header/source visibility matters because `gnu_symbol_visibility: 'hidden'` is enforced, while GIR generation only covers public API plus capture sources.

## `sources/sysprof/src/libsysprof/sysprof-address-layout-private.h`
- Purpose: private declaration of `SysprofAddressLayout`, a `GObject` mapping addresses to `SysprofDocumentMmap` entries.
- Important symbols/config: `take()` appends ownership of mmaps; `lookup()` resolves a `SysprofAddress`.
- Dependencies/integration: tied to `sysprof-document-mmap.h`; used by symbolizers such as debuginfod resolution.
- Risks/study notes: private API suggests layout semantics may change without ABI guarantees.

## `sources/sysprof/src/libsysprof/sysprof-address-layout.c`
- Purpose: implements an address-to-mmap lookup structure with lazy sorting and overlap deduplication, also exposing `GListModel` access to the mmap list.
- Important symbols/config: `compare_mmaps()`, `find_duplicates()`, and `find_by_address()` drive sort/dedupe/bsearch; `mmaps_dirty` delays work until first lookup.
- Dependencies/integration: uses `gtk_tim_sort`, `EggBitset`, and `SysprofDocumentMmap` getters; `g_list_model_items_changed()` notifies consumers after compaction.
- Risks/study notes: overlap handling intentionally drops earlier overlapping entries, favoring later/larger mappings; that improves deterministic lookup but can hide legitimate overlapping views.

## `sources/sysprof/src/libsysprof/sysprof-allocator-private.h`
- Purpose: private arena-style allocator API for internal transient objects and deduplicated C strings.
- Important symbols/config: `alloc()`, `alloc0()`, `dup()`, `cstring()`, `cstring_range()`; refcounted via `g_atomic_rc_box`.
- Dependencies/integration: used heavily by callgraph/descendants code for node allocation without per-object frees.
- Risks/study notes: API assumes allocation never fails in normal paths and returns raw pointers with arena lifetime, not individual ownership.

## `sources/sysprof/src/libsysprof/sysprof-allocator.c`
- Purpose: page-based bump allocator with string interning table.
- Important symbols/config: `SYSPROF_ALLOCATOR_MIN_PAGE_SIZE` is `4*4096`; small allocations are rounded/aligned; oversized allocations can get dedicated power-of-two pages; `cstring()` deduplicates by hash-table lookup.
- Dependencies/integration: GLib allocation, hash tables, and atomic RC box underpin long-lived analysis structures like callgraphs.
- Risks/study notes: `sysprof_allocator_nextpow2()` hardcodes `64 - __builtin_clzl(...)` and shifts literal `1`, which is portability-sensitive for non-64-bit `gsize`; string dedup fast path depends on stable null-terminated inputs.

## `sources/sysprof/src/libsysprof/sysprof-battery-charge.c`
- Purpose: `SysprofInstrument` implementation that samples battery charge counters from Linux sysfs and records them into capture counters.
- Important symbols/config: scans `/sys/class/power_supply`, filters `type == Battery`, defines one combined counter plus per-battery counters, and polls every 0.5s using Dex async I/O.
- Dependencies/integration: depends on `SysprofRecording`, `SysprofCaptureWriter`, Dex futures/AIO, and Linux sysfs files like `charge_now`, `model_name`, `type`.
- Risks/study notes: Linux-only by behavior though not compile-gated here; assumes `charge_now` exists and values are µAh-like integers; if only the combined pseudo-counter would exist, recording is skipped to avoid empty UI rows.

## `sources/sysprof/src/libsysprof/sysprof-battery-charge.h`
- Purpose: public constructor/type declaration for the battery-charge instrument.
- Important symbols/config: classic GObject type macros plus `sysprof_battery_charge_new()`.
- Dependencies/integration: subclasses `SysprofInstrument`; installed as public API.
- Risks/study notes: header is thin; all semantics live in the recorder implementation.

## `sources/sysprof/src/libsysprof/sysprof-bundled-symbolizer-private.h`
- Purpose: private packed on-disk/in-resource symbol record layout used by the bundled symbolizer.
- Important symbols/config: `SysprofPackedSymbol` is explicitly 1-byte aligned and stores address range, pid, string offsets, and tag offset.
- Dependencies/integration: consumed by `sysprof-bundled-symbolizer.c` when decoding `__symbols__` payloads.
- Risks/study notes: struct packing is binary-format relevant; field order and alignment are effectively part of the bundled-symbol blob ABI.

## `sources/sysprof/src/libsysprof/sysprof-bundled-symbolizer.c`
- Purpose: symbolizer that reads a bundled `__symbols__` file from a `SysprofDocument` and resolves addresses via binary search.
- Important symbols/config: `prepare_async()` loads file bytes, `decode()` walks packed records until a zero sentinel, `symbolize()` searches by `(pid, addr)` and constructs `SysprofSymbol` with kind inference from context/name.
- Dependencies/integration: relies on `SysprofDocument`, `SysprofDocumentFile`, private symbol constructors, and the packed format above; designed for pre-bundled symbols rather than live ELF lookup.
- Risks/study notes: `decode()` mutates `GBytes` contents when endianness differs by casting away const, so correctness depends on mutable backing; offset bounds are checked before dereferencing strings, which is the main safety guard.

## `sources/sysprof/src/libsysprof/sysprof-bundled-symbolizer.h`
- Purpose: public type/constructor for the bundled symbolizer.
- Important symbols/config: `sysprof_bundled_symbolizer_new()` returns a `SysprofSymbolizer`.
- Dependencies/integration: public front door to the bundled-symbol path.
- Risks/study notes: behavior depends entirely on presence and correctness of document file `__symbols__`.

## `sources/sysprof/src/libsysprof/sysprof-callgraph-categorize.c`
- Purpose: internal category assignment for a callgraph node based on binary nickname and symbol name.
- Important symbols/config: `_sysprof_callgraph_node_categorize()` pulls `node->summary->symbol` and delegates to `sysprof_categories_lookup()`.
- Dependencies/integration: sits on top of the categories resource parser and the private `SysprofSymbol` fields such as `binary_nick`.
- Risks/study notes: if `binary_nick` is missing, categorization is skipped; no fallback heuristics beyond the rules table.

## `sources/sysprof/src/libsysprof/sysprof-callgraph-frame-private.h`
- Purpose: private constructor for view objects that wrap internal `SysprofCallgraphNode` pointers.
- Important symbols/config: `_sysprof_callgraph_frame_new_for_node()` binds a node to a public `SysprofCallgraphFrame`.
- Dependencies/integration: used by `SysprofCallgraph`, descendants model, and frame child enumeration.
- Risks/study notes: node lifetime is external; frame objects depend on owning callgraph/model remaining alive.

## `sources/sysprof/src/libsysprof/sysprof-callgraph-frame.c`
- Purpose: public-facing wrapper around a callgraph node, exposing symbol/category/children and async queries for traceables and category summaries.
- Important symbols/config: implements `GListModel`; `list_traceables_async()` delegates to `sysprof_callgraph_list_traceables_for_node_async()`, while `summarize_async()` counts inherited categories from top-level descendant nodes.
- Dependencies/integration: tightly coupled to internal `SysprofCallgraphNode`, category summary objects, and document bitset indices.
- Risks/study notes: uses weak pointer to the parent callgraph, so many getters return `NULL` after callgraph disposal; summarization excludes `PRESENTATION` and only counts top-level descendant samples.

## `sources/sysprof/src/libsysprof/sysprof-callgraph-frame.h`
- Purpose: public API for per-node callgraph traversal and summarization.
- Important symbols/config: getters for symbol/augment, `is_leaf()`, async traceable listing, async category summarization.
- Dependencies/integration: consumers treat frames as list-model nodes produced by `SysprofCallgraph` or descendants views.
- Risks/study notes: augment accessors expose opaque caller-owned storage semantics defined by the callgraph builder.

## `sources/sysprof/src/libsysprof/sysprof-callgraph-private.h`
- Purpose: internal structure definitions for callgraph summaries, nodes, and the full callgraph object.
- Important symbols/config: `SysprofCallgraphNode` stores tree links, summary pointer, augment storage, category bits, top-level flag, and 24-bit count; defines `SYSPROF_CALLGRAPH_CATEGORY_INHERIT`.
- Dependencies/integration: central private contract used by frame, symbol list, descendants model, and category code.
- Risks/study notes: category is bit-packed and count width is limited to 24 bits per node field; heavy internal coupling means layout changes ripple widely.

## `sources/sysprof/src/libsysprof/sysprof-callgraph-symbol-private.h`
- Purpose: private factory for a symbol-oriented `GListModel` over callgraph summaries.
- Important symbols/config: `_sysprof_callgraph_symbol_list_model_new()`.
- Dependencies/integration: used by `sysprof_callgraph_list_symbols()` and `list_callers()`.
- Risks/study notes: model depends on stable `GPtrArray` ownership from the callgraph internals.

## `sources/sysprof/src/libsysprof/sysprof-callgraph-symbol.c`
- Purpose: implements public `SysprofCallgraphSymbol` wrappers and an internal `GListModel` that materializes them from a symbol array.
- Important symbols/config: wrapper exposes `symbol`, `callgraph`, and summary augment; list model lazily creates wrapper objects in `get_item()`.
- Dependencies/integration: depends on internal callgraph summary hash and symbol arrays built by `sysprof-callgraph.c`.
- Risks/study notes: `sysprof_callgraph_symbol_list_model_dispose()` chains to `sysprof_callgraph_symbol_parent_class`, which looks suspicious because this type’s parent is the list-model class, not `SysprofCallgraphSymbol`; worth auditing as a likely copy/paste bug.

## `sources/sysprof/src/libsysprof/sysprof-callgraph-symbol.h`
- Purpose: public symbol-wrapper API for callgraph symbol lists.
- Important symbols/config: `sysprof_callgraph_symbol_get_symbol()` and `get_summary_augment()`.
- Dependencies/integration: returned by symbol/caller list-model APIs.
- Risks/study notes: intentionally lightweight; real identity is still the underlying `SysprofSymbol`.

## `sources/sysprof/src/libsysprof/sysprof-callgraph.c`
- Purpose: core callgraph builder and query engine over `SysprofDocumentTraceable` stacks.
- Important symbols/config: builds a tree rooted at synthetic `everything`, supports flags for threads, hiding system libs, bottom-up ordering, categorization, process filtering, left-heavy sort, and process merging; exposes symbol/caller/traceable/descendant queries.
- Dependencies/integration: depends on document symbolization, private symbol helpers, `SysprofAllocator`, `EggBitset`, descendants model, and frame/symbol wrappers; async construction runs in a worker thread.
- Risks/study notes: code explicitly acknowledges races if `traceables` model mutates during build; `sort_by_size_asc()` incorrectly reads both operands from `a`, so bitset intersection ordering optimization is buggy; many behaviors depend on synthetic root/process/thread symbols being stable across symbolization.

## `sources/sysprof/src/libsysprof/sysprof-callgraph.h`
- Purpose: public API surface for callgraph navigation, filtering, augmentation, descendants, and per-frame helpers.
- Important symbols/config: defines `SysprofAugmentationFunc`, `SysprofCallgraphCategory`, and `SysprofCallgraphFlags`.
- Dependencies/integration: central analysis API layered on top of `SysprofDocument`, `SysprofSymbol`, and `GListModel`.
- Risks/study notes: category enum values are part of public API, while `SYSPROF_CALLGRAPH_CATEGORY_LAST` is explicitly not ABI.

## `sources/sysprof/src/libsysprof/sysprof-categories-private.h`
- Purpose: private interface for rule-based callgraph categorization.
- Important symbols/config: constructor/free plus `sysprof_categories_lookup()`.
- Dependencies/integration: used by callgraph categorization code and backed by the compiled `categories.txt` resource.
- Risks/study notes: private-only, so rule format and API are free to evolve.

## `sources/sysprof/src/libsysprof/sysprof-categories.c`
- Purpose: loads category rules from the compiled resource and matches symbol names by exact/prefix/suffix per binary nickname.
- Important symbols/config: `Rule` packs `kind`, `inherit`, and 5-bit category; parser treats `binary_nick:` lines as groups and rule lines as `match category [inherit]`.
- Dependencies/integration: calls `g_resources_lookup_data()` for `/org/gnome/libsysprof/categories.txt`, uses `line_reader`, and maps category nicknames via `GEnumClass`.
- Risks/study notes: parser assumes rules appear under a previously parsed group; malformed resource content can hit assertions via `sysprof_categories_add_rule()` if `binary_nick` was never set.

## `sources/sysprof/src/libsysprof/sysprof-category-summary-private.h`
- Purpose: private struct definition for category summary objects.
- Important symbols/config: stores category, raw count, and total count used for fraction calculation.
- Dependencies/integration: populated by `sysprof_callgraph_frame_summarize_async()`.
- Risks/study notes: layout is private but directly mutated by internal builders rather than setter APIs.

## `sources/sysprof/src/libsysprof/sysprof-category-summary.c`
- Purpose: implements read-only category summary objects and localized category-name mapping.
- Important symbols/config: exposes `category`, `category-name`, and `fraction`; `_sysprof_callgraph_category_get_name()` maps enum values to translatable labels.
- Dependencies/integration: used by frame summarization results and depends on `sysprof-enums.h` plus gettext macros.
- Risks/study notes: `get_fraction()` divides by `total` with no explicit zero guard; callers currently seem expected to avoid zero-total summaries.

## `sources/sysprof/src/libsysprof/sysprof-category-summary.h`
- Purpose: public API for summarized callgraph category results.
- Important symbols/config: getters for category, localized name, and fraction.
- Dependencies/integration: intended as the output row type for frame summary models.
- Risks/study notes: no raw count getter is exposed publicly in the visible API.

## `sources/sysprof/src/libsysprof/sysprof-controlfd-instrument-private.h`
- Purpose: private declaration for the control-FD instrument used to ingest capture data from spawned targets.
- Important symbols/config: `_sysprof_controlfd_instrument_new()` and final type declaration.
- Dependencies/integration: subclasses internal `SysprofInstrument`.
- Risks/study notes: fully private, reflecting that control-FD protocol is internal machinery rather than stable API.

## `sources/sysprof/src/libsysprof/sysprof-controlfd-instrument.c`
- Purpose: Unix-only instrument that negotiates a control socket with a spawned process, receives `"CreatRing\0"` requests, hands back mapped-ring FDs, drains raw capture frames, and cats them into the recording.
- Important symbols/config: `prepare()` injects `SYSPROF_CONTROL_FD` into the spawnable; `record_fiber()` builds a temp capture writer on a memfd, registers `GSource`s per ring, and later concatenates into the real writer.
- Dependencies/integration: ties together `SysprofSpawnable`, `GUnixConnection`, `MappedRingBuffer`, `mapped_ring_buffer_create_source_full()`, raw frame writer `_sysprof_capture_writer_add_raw()`, and Dex async I/O.
- Risks/study notes: `if (!(mem_fd = sysprof_memfd_create (...)))` is a bad failure check because `-1` is truthy and `0` is falsely treated as failure; protocol literal `"CreatRing\0"` and raw frame acceptance are binary/protocol sensitive.

## `sources/sysprof/src/libsysprof/sysprof-cpu-info-private.h`
- Purpose: private mutators for otherwise read-mostly CPU info objects.
- Important symbols/config: setters for `core_id` and `model_name`.
- Dependencies/integration: complements public `SysprofCpuInfo` getters.
- Risks/study notes: private setters imply instances may be initially constructed and then enriched later.

## `sources/sysprof/src/libsysprof/sysprof-cpu-info.c`
- Purpose: simple GObject model for CPU metadata.
- Important symbols/config: construct-only properties `id`, `core-id`, `model-name`; private setters notify on mutation.
- Dependencies/integration: used by higher-level CPU discovery/presentation code not shown here.
- Risks/study notes: minimal logic; ABI is mainly property names and getter behavior.

## `sources/sysprof/src/libsysprof/sysprof-cpu-info.h`
- Purpose: public read API for per-CPU metadata objects.
- Important symbols/config: getters for CPU ID, core ID, and model name.
- Dependencies/integration: public model type within libsysprof analysis/UI surfaces.
- Risks/study notes: no constructor is exposed here, reinforcing producer-controlled creation.

## `sources/sysprof/src/libsysprof/sysprof-cpu-usage.c`
- Purpose: instrument that samples per-CPU utilization and frequency, publishing capture counters for each CPU plus a combined usage counter.
- Important symbols/config: reads `/proc/stat` and `/sys/devices/system/cpu/cpu*/cpufreq/*`; defines two counters per CPU (`CPU Percent`, `CPU Frequency`) plus one combined percent; polling interval is 0.2s.
- Dependencies/integration: uses Dex AIO to batch reads, `SysprofCaptureWriter` counter APIs, and Linux proc/sysfs formats.
- Risks/study notes: Linux-specific behavior is assumed; utilization math divides by total tick delta and can misbehave if a delta is zero; frequency sampling silently falls back to `0` when cpufreq files are absent.

## `sources/sysprof/src/libsysprof/sysprof-cpu-usage.h`
- Purpose: public constructor/type declaration for CPU-usage recording.
- Important symbols/config: `sysprof_cpu_usage_new()`.
- Dependencies/integration: another public `SysprofInstrument`.
- Risks/study notes: semantics depend on Linux runtime files, not encoded in the API contract here.

## `sources/sysprof/src/libsysprof/sysprof-dbus-monitor.c`
- Purpose: instrument that spawns `dbus-monitor --profile --binary`, reads raw D-Bus message bytes, and records them as capture frames.
- Important symbols/config: supports either explicit bus address or `G_BUS_TYPE_SESSION/SYSTEM`; enforces `MAX_EMBEDDABLE_MESSAGE_SIZE` and tags oversized messages with `SYSPROF_CAPTURE_DBUS_FLAGS_MESSAGE_TOO_LARGE`.
- Dependencies/integration: depends on external `dbus-monitor` executable, `g_dbus_message_bytes_needed()` for framing, subprocess stdout piping, and capture writer DBus APIs.
- Risks/study notes: tool availability and output compatibility are external dependencies; system-bus policy handling is explicitly incomplete in `list_required_policy()`.

## `sources/sysprof/src/libsysprof/sysprof-dbus-monitor.h`
- Purpose: public API for creating D-Bus monitoring instruments by bus type or explicit address.
- Important symbols/config: constructors plus getters for `bus-type` and `bus-address`.
- Dependencies/integration: public `SysprofInstrument` subtype.
- Risks/study notes: only one of bus type or address is expected to drive recording semantics.

## `sources/sysprof/src/libsysprof/sysprof-debuginfod-symbolizer.c`
- Purpose: symbolizer that resolves user-space addresses via ELF mappings and lazily downloads debug info through `debuginfod`.
- Important symbols/config: `GInitable` creation fails cleanly when debuginfod support is unavailable; `symbolize()` uses `SysprofAddressLayout` lookup, ELF loader caching, build-id fetch, debug-link injection, and address-to-symbol conversion.
- Dependencies/integration: optional Meson dependency, `SysprofElfLoader`, `SysprofDebuginfodTask`, private document loader/task APIs, and mount namespace/path resolution.
- Risks/study notes: caches failures by path, not build-id, so path reuse edge cases could suppress future success; only user-space/native mmap lookups are handled, not kernel/context-switch paths.

## `sources/sysprof/src/libsysprof/sysprof-debuginfod-symbolizer.h`
- Purpose: public API for the optional debuginfod-backed symbolizer.
- Important symbols/config: `sysprof_debuginfod_symbolizer_new(GError **)` is availability-gated as `SYSPROF_AVAILABLE_IN_48`.
- Dependencies/integration: consumer must handle construction failure when debuginfod support is missing.
- Risks/study notes: runtime availability is not guaranteed even if the header is present.

## `sources/sysprof/src/libsysprof/sysprof-debuginfod-task-private.h`
- Purpose: private task abstraction for debuginfod downloads, integrated with document-task progress/cancellation reporting.
- Important symbols/config: `sysprof_debuginfod_task_find_debuginfo()` returns a `SysprofElf`.
- Dependencies/integration: directly includes `<elfutils/debuginfod.h>` and private document/ELF task types; only built when Meson enables debuginfod sources.
- Risks/study notes: private header is dependency-heavy by design; unsuitable as stable boundary.

## `sources/sysprof/src/libsysprof/sysprof-debuginfod-task.c`
- Purpose: wraps a debuginfod fetch in a `SysprofDocumentTask` with progress, title, and cancellation integration.
- Important symbols/config: `sysprof_debuginfod_task_progress_cb()` forwards byte progress to `_sysprof_document_task_set_progress()` and aborts on task cancellation; main fetch uses `debuginfod_find_debuginfo()` then maps the result into `SysprofElf`.
- Dependencies/integration: ties elfutils debuginfod client state to Sysprof document-task UI/progress infrastructure.
- Risks/study notes: error mapping is errno-driven; `build_id_string` is passed as raw bytes with size `0`, so correctness depends on debuginfod’s expected API semantics for build-id strings.

## `sources/sysprof/src/libsysprof/sysprof-descendants-model-private.h`
- Purpose: private constructor for a symbol-rooted descendants view over callgraph traces.
- Important symbols/config: `_sysprof_descendants_model_new(callgraph, symbol)`.
- Dependencies/integration: implemented in terms of `SysprofCallgraph` and `SysprofSymbol`.
- Risks/study notes: view semantics are internal and derived, not independently owned data.

## `sources/sysprof/src/libsysprof/sysprof-descendants-model.c`
- Purpose: builds a derived `GListModel` representing stacks below a selected symbol, reusing callgraph summaries but rebuilding a subtree rooted at that symbol.
- Important symbols/config: own arena allocator, synthetic `root` summary bound to the requested symbol, and trace filtering via `sysprof_callgraph_list_traceables_for_symbol()`; optionally re-inserts process/thread nodes depending on callgraph flags.
- Dependencies/integration: depends on document symbolization, callgraph summary hash, private symbol equality helpers, and frame wrapper construction.
- Risks/study notes: descendant traces are rebuilt from raw traceables rather than reusing existing callgraph nodes, so counts/categories can diverge if symbolization logic changes between constructions; stack depth is capped at 128 here, lower than the main callgraph builder’s 1024.
