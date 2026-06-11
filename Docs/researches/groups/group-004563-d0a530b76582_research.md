## `sources/bpf-next/tools/perf/util/target.h`
Defines `struct target`, the central capture-target description used by perf record/top style code: pid/tid/cpu selectors, BPF selector, inheritance, mmap/per-thread/per-cpu knobs, and delayed start. Inline helpers encode common policy decisions such as “has task/cpu”, `target__enable_on_exec()`, and `target__uses_dummy_map()`, so this header carries behavior, not just data. Main integration points are `target__validate()`, `parse_uid()`, and `target__strerror()` implemented elsewhere; key risk is conflicting selector combinations, reflected in the custom negative `target_errno` namespace.

## `sources/bpf-next/tools/perf/util/term.c`
Small terminal utility implementation: `get_term_dimensions()` resolves rows/cols from `LINES`/`COLUMNS`, then `ioctl(TIOCGWINSZ)`, then hardcoded `25x80`; `set_term_quiet_input()` switches stdin to non-canonical, no-echo polling mode. Depends on libc, `termios`, and optional `TIOCGWINSZ`. Risk is minimal error handling: `tcgetattr`/`tcsetattr` return values are ignored, so callers must assume best-effort terminal state changes.

## `sources/bpf-next/tools/perf/util/term.h`
Declares the terminal helpers and forward-declares `termios`/`winsize` to avoid pulling heavy system headers into every user. Integration role is narrow: shared ABI surface for TUI/interactive perf code. Study note: there is no restore helper here; callers must save and later reapply the old `termios`.

## `sources/bpf-next/tools/perf/util/thread-stack.c`
Implements synthetic thread call stack reconstruction from branch/call/return samples, plus optional branch ring-buffer capture and call/return export via `call_return_processor`. Important symbols are `struct thread_stack`, `struct thread_stack_entry`, `thread_stack__event()`, `thread_stack__process()`, sampling helpers, late-sample trimming, retpoline handling, and per-CPU idle-thread special-casing. Dependencies are broad: `thread`, `machine`, `symbol`, `call-path`, perf sample flags, and branch stack ABI types; this file sits in the middle of perf’s callchain reconstruction pipeline. Main risks are heuristic mismatch recovery (`no_call`, `no_return`, `non_call`, trace discontinuities, kernel/user transitions, x86 retpoline detection), so study it as state-machine code with many edge-case recovery paths rather than a simple stack implementation.

## `sources/bpf-next/tools/perf/util/thread-stack.h`
Public interface for thread-stack synthesis and call/return export. It defines the exported `call_return` and `call_return_processor` contracts, flags describing mismatches, and APIs for event ingestion, stack sampling, flushing, and teardown. Integration role is to let record/report code either build synthetic callchains or consume paired call/return intervals; study note: behavior depends heavily on perf sample flag semantics and caller-selected mode (`thread_stack__event()` vs `thread_stack__process()`).

## `sources/bpf-next/tools/perf/util/thread.c`
Owns lifecycle and mutable state for `struct thread`: map sharing/cloning, comm history, namespace history, ELF machine detection, fork inheritance, memory reads via mapped DSOs, and cleanup of LBR stitch state. Important routines are `thread__new/delete/get/put`, `thread__init_maps`, comm/namespaces setters, `thread__fork`, `thread__e_machine`, and `thread__memcpy`. Dependencies include maps/machine/session, unwind setup, procfs, namespaces, comm lists, and RC/refcount wrappers; this file is a core glue layer between event processing and address/symbol resolution. Risks center on lifetime/locking correctness, mixed live/offline fallback logic, and the cached `e_machine`/`e_flags` path, which influences unwind and stack code.

## `sources/bpf-next/tools/perf/util/thread.h`
Defines the `thread` object layout and a large accessor API. Key fields are maps, pid/tid lineage, comm/namespaces histories guarded by rwsems, thread stack pointer, nsinfo, source-code state, ELF machine metadata, and optional LBR stitching state; inline helpers make this header performance-sensitive and widely included. Integration role is foundational across perf util code; study note: many invariants are encoded only by accessor usage and comments, especially around reference counting and lock annotations.

## `sources/bpf-next/tools/perf/util/thread_map.c`
Builds `perf_thread_map` instances from `/proc`, from explicit pid/tid strings, or from serialized perf events, and can populate cached comm strings. Important pieces are `thread_map__new_*`, `thread_map__read_comms`, `thread_map__new_event`, `thread_map__has`, and `thread_map__remove`. Dependencies are procfs, `strlist`, internal threadmap allocation helpers, and perf event thread-map record layout; it is the user-facing thread-selection materializer for perf stat/record style code. Risks are mostly around procfs races and partial allocation growth when enumerating all tasks.

## `sources/bpf-next/tools/perf/util/thread_map.h`
Declares the thread-map constructors and small utility operations. Integration role is simple: stable interface over the internal/perf thread-map representation from `<perf/threadmap.h>`. Study note: the actual object layout lives outside this header, so callers should treat maps as opaque refcounted containers.

## `sources/bpf-next/tools/perf/util/threads.c`
Implements the machine-local thread table: a sharded hashmap by TID with per-shard rwsem and a tiny “last match” cache. Core operations are `threads__init/exit`, `threads__find`, `threads__findnew`, `threads__remove(_all_threads)`, and iteration. Dependencies are `hashmap`, `thread` refcounting, and the `THREADS__TABLE_SIZE` sharding policy; integration role is fast thread lookup/creation during event processing. Risk areas are concurrency and cache ownership, but the code carefully retains refs for both map entries and `last_match`.

## `sources/bpf-next/tools/perf/util/threads.h`
Declares the sharded `threads` container and its API. Important configuration is `THREADS__TABLE_BITS/SIZE`, which fixes shard count at compile time. Study note: behavior depends on external `thread` refcount discipline; this header exposes the container shape because callers may embed it directly.

## `sources/bpf-next/tools/perf/util/time-utils.c`
Parses and formats perf time intervals, including absolute `sec.nsec` ranges, comma-separated multiple ranges, and percent-based slices over a session’s sample-time span. Important functions are `parse_nsec_time`, `perf_time__parse_str`, `perf_time__percent_parse_str`, `perf_time__parse_for_ranges_reltime`, skip predicates, and timestamp formatters. Dependencies include `perf_session`, `evlist` first/last sample times, libc parsing, and kernel time constants; this code underpins `--time` style filtering. Risks are string-format ambiguity and silent assumptions about sorted non-overlapping intervals.

## `sources/bpf-next/tools/perf/util/time-utils.h`
Public interface for time-interval parsing and formatting plus inline `rdclock()` on `CLOCK_MONOTONIC`. Integration role is shared utility for CLI parsing and reporting. Study note: the relative-time API requires session metadata to be populated, and the header makes that dependency visible via forward-declared `perf_session`.

## `sources/bpf-next/tools/perf/util/tool.c`
Initializes the `perf_tool` callback table with defaults/stubs, provides the compressed-event handler when zstd is enabled, and builds a delegate wrapper that forwards every callback to another tool. Key symbols are `perf_tool__init()`, `perf_tool__compressed_is_stub()`, many `process_event_*_stub` handlers, and `delegate_tool__init()`. Dependencies include perf event/session abstractions, optional zstd support, and event pretty-printers for trace dumping; this file defines the dispatch behavior for nearly all event-processing frontends. Main risk is feature-flag sensitivity: compressed event support, ordered-events behavior, and stub defaults can silently change what a tool actually handles.

## `sources/bpf-next/tools/perf/util/tool.h`
Defines the callback types and the `struct perf_tool` vtable-like object used across perf event processing. Important configuration bits are `ordered_events`, timestamp-ordering requirements, namespace/cgroup interest flags, split/deferred-callchain behavior, and feature-header display mode. Integration role is central API contract between session readers and consumers; study note: every callback signature maps to a specific perf record family, so this header is the event ABI surface for tools.

## `sources/bpf-next/tools/perf/util/tool_pmu.c`
Implements the synthetic “tool” PMU, exposing software-derived counters such as `duration_time`, user/system CPU time, topology counts, SMT, persistent-memory presence, TSC frequency, and targeting metadata. Important symbols are the event name table, `tool_pmu__read_event`, `evsel__tool_pmu_prepare_open/open/read`, and `tool_pmu__new`. Dependencies include topology, `/proc/stat` and `/proc/<pid>/stat` parsing, cpu maps, cgroups, counts accumulation, and architecture-specific weak hooks for slots/TSC. Risks are platform-conditionals and semantic quirks: some events only exist on first cpu/thread slot, sampling is explicitly rejected, and `/proc` field parsing is brittle by definition.

## `sources/bpf-next/tools/perf/util/tool_pmu.h`
Declares the tool-PMU event enum and its helper APIs. The enum itself is important configuration because values are stored in `attr.config`. Study note: consumers must honor `tool_pmu__skip_event()` and the arch-dependent weak hooks, otherwise event exposure will differ across builds.

## `sources/bpf-next/tools/perf/util/top.c`
Formats the dynamic header line for `perf top` and resets its sampling counters after each refresh. `perf_top__header_snprintf()` computes IRQ/sample rates, host/guest percentages, exact/lost/drop counters, event name, target scope, and CPU selection text, using `record_opts.target` and `evlist` metadata. Dependencies are `perf_top`, `evsel`, `target`, global `perf_guest`, and cpu-map helpers; integration role is purely presentation but tied directly to live-recording state. Risk is mostly formatting correctness and divide-by-zero handling around short refresh windows.

## `sources/bpf-next/tools/perf/util/top.h`
Defines the `perf_top` state object, including the embedded `perf_tool`, recording options, sample counters, UI mode flags, filtering state, queueing for ordered events, and terminal size. Integration role is the shared state bundle for perf-top implementations. Study note: this header shows how many subsystems top spans: recording, histograms, event ordering, annotation, and optional TUI.

## `sources/bpf-next/tools/perf/util/topdown.c`
Provides a weak default for `arch_topdown_sample_read()` that returns false. Its only purpose is to let arch-specific code override topdown sampling support without ifdef-heavy call sites. Risk is low; study note: any nontrivial behavior comes from another translation unit, not here.

## `sources/bpf-next/tools/perf/util/topdown.h`
Minimal declaration of the topdown sample-read hook. Integration role is a tiny abstraction boundary for architecture-specific metric support. Study note: absence of more API here is intentional; the hook is capability-like, not a framework.

## `sources/bpf-next/tools/perf/util/tp_pmu.c`
Enumerates tracepoint PMU events from tracingfs and exposes helpers to resolve IDs, check event presence, and feed generic PMU event callbacks. Important functions are `tp_pmu__id`, `tp_pmu__for_each_tp_event/sys`, `tp_pmu__for_each_event`, `tp_pmu__num_events`, and `tp_pmu__have_event`. Dependencies are tracing-path helpers, directory IO wrappers, PMU metadata callbacks, and perf PMU typing; integration role is discovery/metadata plumbing for tracepoint event selection. Risks come from filesystem races and string-based `sys:event` parsing.

## `sources/bpf-next/tools/perf/util/tp_pmu.h`
Declares the tracepoint PMU enumeration interface and callback types. It bridges low-level tracingfs traversal to generic PMU enumeration code. Study note: the API is purely discovery/metadata; it does not configure sampling.

## `sources/bpf-next/tools/perf/util/trace-event-info.c`
Serializes tracing metadata into the perf tracing-data payload: header files, selected event formats, ftrace metadata, placeholder kallsyms payload, printk formats, and saved cmdlines. Important flow is `tracing_data_get()`/`tracing_data_put()` plus helpers that resolve tracepoint IDs/names and build the selected tracepoint path list from `evsel` attrs. Dependencies include tracingfs/debugfs layout, `tracepoint.h` iteration macros, temp-file handling, and raw file I/O; this file is part of the perf.data side-channel for tracepoint decoding. Risks are heavy reliance on filesystem conventions and partial-write/error-path complexity.

## `sources/bpf-next/tools/perf/util/trace-event-parse.c`
Wraps libtraceevent parsing helpers and adds perf-specific utilities for common fields, pretty-printing, task-state parsing, printk/cmdline table ingestion, and symbolic flag evaluation. Important symbols are `common_*`, `raw_field_value`, `event_format__fprintf`, `parse_task_states`, `parse_ftrace_printk`, `parse_saved_cmdline`, and `eval_flag`. Dependencies are `tep_*` types/functions and trace-event format ASTs; integration role is decoding/formatting support once tracing metadata is loaded. Risk is mostly cached-offset assumptions for “common” fields and the limited hardcoded flag table in `eval_flag()`.

## `sources/bpf-next/tools/perf/util/trace-event-read.c`
Reads the serialized tracing-data payload back from a perf data stream, reconstructing a `tep_handle` configuration and optional printk/cmdline registries. Core flow is `trace_report()`: validate magic/version, set endian/word/page size, then read header/ftrace/event metadata and optional saved-cmdline blocks. Dependencies are the writer’s binary format from `trace-event-info.c`, libtraceevent parsers, and optional “repipe” mode that mirrors bytes to stdout. Main risk is format fragility: the code is tightly coupled to the writer’s field order and size conventions.

## `sources/bpf-next/tools/perf/util/trace-event-scripting.c`
Implements scripting-engine registration and fallback behavior for Python/Perl trace-event scripts, plus sample-flag stringification. Important pieces are the `script_spec` registry, `script_spec__lookup/for_each`, `scripting_context__update`, unsupported-op stubs, and `perf_sample__sprintf_flags()`. Dependencies include optional libpython/libperl/libtraceevent build flags, `evsel__tp_format()`, and perf sample flag ABI. Integration role is plugin registration and scripting context propagation; risk is mostly build-time capability mismatch and the nontrivial flag-to-string encoding logic.

## `sources/bpf-next/tools/perf/util/trace-event.c`
Owns the global libtraceevent handle used for tracepoint format lookup and function-resolution registration. Important functions are `trace_event__init`, lazy global init in `trace_event__init2`, `trace_event__register_resolver`, and `trace_event__tp_format(_id)`. Dependencies are tracingfs format files, plugin loading, and machine-specific resolver callbacks; integration role is tracepoint format caching for the rest of perf util. Study note: the comment explicitly calls out missing global cleanup, so this is intentionally process-lifetime state.

## `sources/bpf-next/tools/perf/util/trace-event.h`
Public interface for trace-event metadata, tracepoint format loading, tracing-data serialization, scripting ops, and sample-flag formatting. Important configuration is the libtraceevent version compatibility macro and `tep_field_is_relative()` shim. Integration role is broad: tracepoint decoding, scripting, and tracing-data transport all meet here. Study note: this header exposes multiple subsystems because perf’s tracepoint path is layered atop libtraceevent rather than hiding it.

## `sources/bpf-next/tools/perf/util/trace.h`
Tiny feature-gated interface for BPF-backed trace summary support. With `HAVE_BPF_SKEL`, it exposes lifecycle and printing functions; otherwise it compiles to stubs. Integration role is to let higher-level trace code call summary hooks without ifdefs. Risk is semantic drift between stub and real implementations if callers forget to check return values.

## `sources/bpf-next/tools/perf/util/trace_augment.h`
Feature-gated declarations for augmented syscall tracing via BPF skeletons. Important exported operations prepare BPF, create/read output maps, filter PIDs, resolve programs by title, and clean up. Integration role is optional syscall enrichment plumbing; without `HAVE_BPF_SKEL`, all calls become benign stubs or failure returns. Study note: the header makes the fallback contract explicit, so callers must handle “feature absent” cleanly.

## `sources/bpf-next/tools/perf/util/tracepoint.c`
Contains low-level tracepoint existence checks. `tp_event_has_id()` verifies a tracepoint directory has an `id` file, and `is_valid_tracepoint()` maps `sys:event` to `sys/event/id` under tracingfs and checks availability. Dependencies are tracing-path helpers and `fncache` file existence utilities. Risk is low, but validation is purely filesystem-based, so transient tracingfs state can change results.

## `sources/bpf-next/tools/perf/util/tracepoint.h`
Defines the tracepoint directory iteration macros `for_each_event` and `for_each_subsystem` plus the validation API. Integration role is convenience glue for tracingfs walkers elsewhere in perf. Study note: these macros bake in directory-type and `id`-file assumptions, so they are more opinionated than generic iterators.

## `sources/bpf-next/tools/perf/util/trigger.h`
Header-only trigger state machine for one-shot or cyclic event notifications, intended for signal-like coordination. Important symbols are `struct trigger`, state enum, `trigger_on/ready/hit/off/error`, and `DEFINE_TRIGGER`; the `TRIGGER_WARN_ONCE` macro enforces expected transitions. Integration role is generic synchronization utility. Risk: only `state` is `volatile`; there is no real atomicity or memory-ordering, so this is lightweight state tracking, not a lock-free concurrency primitive.

## `sources/bpf-next/tools/perf/util/tsc.c`
Handles perf time <-> TSC conversion, reading conversion parameters from `perf_event_mmap_page`, synthesizing `PERF_RECORD_TIME_CONV`, and formatting that record for dumps. Important functions are `perf_time_to_tsc`, `tsc_to_perf_time`, `perf_read_tsc_conversion`, `perf_event__synth_time_conv`, and `perf_event__fprintf_time_conv`. Dependencies are perf mmap-page ABI fields, memory barriers, synthetic event emission, and optional arch `rdtsc()`. Risks are ABI-version sensitivity and the retry loop around the mmap-page sequence lock.

## `sources/bpf-next/tools/perf/util/tsc.h`
Declares the conversion structure and API. Important fields are `time_shift`, `time_mult`, `time_zero`, and the “short time” support fields used for wrapped counters. Integration role is shared ABI helper between event readers and report/dump code. Study note: `arch_get_tsc_freq()` is declared here but implemented elsewhere or weakly stubbed.

## `sources/bpf-next/tools/perf/util/units.c`
Miscellaneous unit parsing/formatting helpers. `parse_tag_value()` parses suffixed numeric values using caller-provided tag tables; `convert_unit*()` scales decimal K/M/G; `unit_number__scnprintf()` scales binary B/K/M/G by 1024. Dependencies are minimal. Risk is that decimal scaling and binary scaling coexist in different helpers, so callers must choose intentionally.

## `sources/bpf-next/tools/perf/util/units.h`
Declares the unit helpers and `struct parse_tag`. Integration role is generic formatting/parsing support across perf util code. Study note: there is no locale handling or richer unit system here; these are deliberately simple helpers.

## `sources/bpf-next/tools/perf/util/unwind-libdw.c`
Implements DWARF-based user stack unwinding on top of elfutils `libdwfl`, using perf’s sampled register set and user stack dump plus mapped DSOs as memory sources. Important flow: module reporting (`__report_module`), memory/register callbacks, `dwfl_thread_state_registers`, frame walking in `frame_callback`, and exported `unwind__get_entries`. Dependencies are extensive: libdw/libdwfl, DSO/map/thread lookup, perf register architecture mapping, and cached per-address-space `Dwfl` storage in `maps`. Risks are high: unwind accuracy depends on correct `e_machine`/register translation, module reporting, and mixed stack-vs-DSO memory reads; failure handling is intentionally best-effort in some modes.

## `sources/bpf-next/tools/perf/util/unwind-libdw.h`
Declares libdw-specific unwind state used by the implementation and the invalidation hook used when maps change. Integration role is narrow and build-gated by `HAVE_LIBDW_SUPPORT`. Study note: the flexible-array `entries[]` shows that unwinding collects first, then emits in caller/callee order later.

## `sources/bpf-next/tools/perf/util/unwind-libunwind-local.c`
Alternative DWARF unwinder built on local libunwind APIs, including custom remote-address-space callbacks over perf samples, ELF `.eh_frame_hdr` / `.debug_frame` parsing, and per-arch register access. Important pieces are encoded-value readers, unwind-spec discovery, `find_proc_info`, memory/register accessors, `_unwind__prepare_access`, and `_unwind__get_entries`. Dependencies include libunwind internals, ELF parsing, perf register mapping, maps/DSOs, and optional arch-specific helpers. Risk is highest here: this code reimplements enough unwind metadata discovery to be subtle, architecture-sensitive, and easy to break on unusual binaries or partial symbol sources.

## `sources/bpf-next/tools/perf/util/unwind-libunwind.c`
Thin dispatch layer selecting the appropriate `unwind_libunwind_ops` based on environment arch and DSO bitness, then forwarding prepare/flush/finish/get-entries calls. Important symbols are weak arch-op pointers and `unwind__prepare_access`. Dependencies are machine env arch strings, DSO type detection, and the ops stored in `maps`. Study note: unsupported arch/bitness combinations degrade quietly after a warning, so missing unwind support may appear as “no frames” rather than hard failure.

## `sources/bpf-next/tools/perf/util/unwind.h`
Public unwind abstraction used by callchain code. It defines `unwind_entry`, callback types, the libunwind ops vtable, and build-gated inline stubs when DWARF/unwind support is absent. Integration role is the stable API boundary hiding whether perf was built with libunwind/libdw support. Study note: `best_effort` is part of the contract only for `unwind__get_entries`, not the lower setup functions.

## `sources/bpf-next/tools/perf/util/usage.c`
Very small error-reporting module. It defines the main usage/help strings and a replaceable `usage_routine`, defaulting to `usage_builtin()` which prints the provided usage string and exits with code 129. Integration role is common CLI failure behavior. Risk is essentially none.

## `sources/bpf-next/tools/perf/util/util.c`
Large miscellaneous utility file: global mode flags (`perf_host/guest`, singlethreaded), sysctl reads, directory creation/removal, cpumask formatting, perf-data cleanup, directory listing, paranoid checks, debuginfod environment setup, chroot-aware filename rewriting, dynamic array growth, and fallback wrappers like `sched_getcpu`/`scandirat`. Important symbols include `event_attr_init`, `rm_rf_depth_pat`, `cpumask_to_cpulist`, `perf_event_paranoid_check`, `perf_debuginfod_setup`, `filename_with_chroot`, and `do_realloc_array_as_needed`. Dependencies span proc/sysfs wrappers, capability checks, bitmap helpers, and string-list utilities; this file is general infrastructure used all over perf. Risks are heterogeneous: some helpers mutate input buffers, some encode policy, and `do_realloc_array_as_needed` allocates a new buffer without freeing the old one, so callers rely on ownership conventions outside this function.

## `sources/bpf-next/tools/perf/util/util.h`
Umbrella utility header exporting global flags, helpers, fallback declarations, and small inline helpers like `host_is_bigendian()`. Integration role is broad and low-level; many perf util files depend on it. Study note: it mixes policy knobs (`exclude_GH_default`, host/guest selection) with generic helpers, so inclusion often brings more global state than expected.

## `sources/bpf-next/tools/perf/util/values.c`
Aggregates read values by `(pid, tid, evsel)` and prints them either as a pretty per-thread table or raw tuples. Important functions are `perf_read_values_init/destroy`, thread/counter growth helpers, `perf_read_values_add_value`, and the two display paths. Dependencies are `evsel__name`, debug logging, and dynamic arrays. Risks are in manual realloc growth and formatting scalability; the data model is intentionally simple and potentially O(threads * counters) for updates/printing.

## `sources/bpf-next/tools/perf/util/values.h`
Declares the `perf_read_values` aggregate structure and its API. Integration role is limited to stat/report-style code that wants to accumulate counts before display. Study note: the structure is not opaque, so callers can inspect it directly but must preserve its allocation invariants.

## `sources/bpf-next/tools/perf/util/vdso.c`
Extracts live vDSO images into temporary files, handles 32-bit/x32 compat helpers on 64-bit hosts, registers resulting DSOs on a machine, and cleans them up on exit. Important functions are `machine__findnew_vdso`, `machine__exit_vdso`, `machine__find_vdso`, compat-copy helpers, and `dso__is_vdso`. Dependencies include map scanning (`find-map.c`), machine/thread DSO type detection, temp-file I/O, external helper binaries like `perf-read-vdso32`, and DSO registration. Risks are platform/build sensitivity, temp-file lifecycle, and reliance on helper executables for compat vDSOs.
