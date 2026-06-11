## `sources/bpf-next/tools/perf/util/scripting-engines/trace-event-python.c`
- Purpose: implements perf’s embedded Python scripting engine, translating `perf_sample`, tracepoint payloads, stats, throttle/switch events, and optional database-export rows into Python callbacks.
- Important symbols/config: `struct tables` caches Python handlers plus `db_export` state; `python_scripting_ops` is the integration entrypoint; `HAVE_LIBTRACEEVENT` gates tracepoint decoding/script generation; `perf_db_export_mode`, `perf_db_export_calls`, and `perf_db_export_callchains` are Python-side switches read from `__main__`.
- Dependencies: heavy use of Python C API, perf internals (`evsel`, `thread`, `machine`, `callchain`, `db-export`, `mem-info`, `perf_regs`), and libtraceevent for tracepoint field parsing/symbolic flag expansion.
- Integration role: bridges perf’s `scripting_ops` callbacks into Python handlers such as `trace_begin`, `trace_end`, per-tracepoint `system__event`, `process_event`, `context_switch`, `auxtrace_error`, and DB table handlers like `sample_table`.
- Risks: most failures are fatal (`Py_FatalError` / `handler_call_die`), so script bugs abort the whole process; `MAX_FIELDS` is a fixed tuple preallocation bound for dynamic handler arguments; `set_regs_in_dict()` sizes its buffer from `sample_regs_intr` and may under-size when only user regs are larger; tracepoint symbol-definition dedupe appears ineffective because `events_defined` is reset per event call.
- Study notes: `get_perf_sample_dict()` is the main schema for Python-visible sample metadata; `python_process_tracepoint()` shows the split between explicit event-field arguments and fallback dict delivery; DB export is not separate codegen, it reuses normal event flow via `db_export__sample()` and table callbacks.

## `sources/bpf-next/tools/perf/util/session.c`
- Purpose: central session engine for opening `perf.data`, validating headers, byte-swapping records, parsing samples, ordering events, decompressing embedded streams, dispatching to `perf_tool`, and cleaning up session state.
- Important symbols/config: `__perf_session__new()`, `perf_session__open()`, `perf_session__process_events()`, `machines__deliver_event()`, `perf_session__process_user_event()`, `perf_event__swap_ops[]`, and the `reader`/`decomp` machinery for mmap-based and decompressed traversal.
- Dependencies: `perf_data`, `evlist`/`evsel`, `machines`/`thread`, `auxtrace`, `ordered-events`, `trace-event`, compression (`zstd`), progress UI, and many record-specific helpers (`branch`, `sample-raw`, `stat`, `perf_regs`, `annotate`).
- Integration role: this is the hub between raw on-disk/in-pipe record streams and higher-level tooling callbacks; it also manages guest machines, kernel maps, deferred callchains, lost-event accounting, and end-of-run warnings.
- Risks: cross-endian handling is broad but incomplete for `PERF_RECORD_SCHEDSTAT_*` (`FIXME` stubs); deferred-callchain buffering copies raw sample events and can retain memory until a later match or final flush; ordering/decompression/mmap paths have many stateful invariants (`one_mmap`, `active_decomp`, file offsets) that are easy to break.
- Study notes: `machines__deliver_event()` is the main type-based dispatcher for kernel/user records; `perf_session__process_user_event()` handles metadata/control records; `perf_event__attr_swap()` and `perf_event__swap_ops[]` are the ABI-sensitive record-layout logic worth reading first when studying file compatibility.

## `sources/bpf-next/tools/perf/util/session.h`
- Purpose: public/session-internal contract for perf session lifecycle, reader/decompression state, and event-processing APIs.
- Important symbols/config: `struct perf_session` owns `header`, `machines`, `evlist`, `auxtrace`, `ordered_events`, `data`, compression state, and mmap shortcuts (`one_mmap_addr`, `one_mmap_offset`); `struct decomp_data` and `struct decomp` describe decompressed event chains.
- Dependencies: includes `trace-event.h`, `event.h`, `header.h`, `machine.h`, `data.h`, `ordered-events.h`, `util/compress.h`, plus kernel perf ABI headers.
- Integration role: exposes constructors/destructors, event peeking/processing, synthetic event delivery, trace detection, CPU bitmap parsing, endian helpers, and architecture discovery for other perf subsystems.
- Risks: the struct has many mutable ownership-bearing pointers (`evlist`, `data`, `active_decomp`, `auxtrace`), so callers must respect initialization and teardown order from `session.c`; `session_done` is global state affecting long-running processing loops.
- Study notes: the header comments accurately frame the object model as session -> machines -> threads; most behavioral details live in `session.c`, but this file shows the persistent state each processing path relies on.

## `sources/bpf-next/tools/perf/util/setns.c`
- Purpose: provides a local `setns(2)` wrapper by issuing the raw syscall.
- Important symbols/config: single exported function `setns(int fd, int nstype)`.
- Dependencies: `unistd.h`, `sys/syscall.h`, and availability of `__NR_setns`; it also includes `namespaces.h` for surrounding perf namespace support.
- Integration role: compatibility shim for builds/platforms where libc may not expose `setns`, allowing perf code to switch namespaces when needed.
- Risks: no feature probing or fallback beyond the raw syscall; behavior is architecture/kernel dependent on `__NR_setns` existing and matching the runtime kernel.
- Study notes: intentionally minimal; the interesting namespace logic is elsewhere, this file only normalizes the syscall surface.

## `sources/bpf-next/tools/perf/util/setup.py`
- Purpose: setuptools build script for the `perf` Python extension module, with compiler/environment probing tailored to kernel-tool builds.
- Important symbols/config: required env vars `CC`, `srctree`, `PYTHON_EXTBUILD_LIB`, `PYTHON_EXTBUILD_TMP`; `clang_has_option()` probes compiler flag support; custom `build_ext`/`install_lib` redirect build directories; `Extension('perf', sources=[.../util/python.c])` defines the module.
- Dependencies: Python `setuptools`, `sysconfig`, `subprocess`, `shlex`, Linux source tree feature test file `tools/build/feature/test-hello.c`, and the external compiler specified by `CC`.
- Integration role: adapts Python extension compilation to perf’s nonstandard tree/build environment and strips GCC-centric sysconfig flags when building with clang.
- Risks: assumes env vars are present and valid; compiler detection is based on `cc -v` stderr text and may be brittle; `CC` tokenization only handles simple space-split command lines; mutating `sysconfig` globals can have surprising side effects in reused build environments.
- Study notes: the key design is “probe then subtract” for unsupported clang flags, rather than maintaining a static allowlist; the extension itself is built from `tools/perf/util/python.c`, not from the scripting-engine file above.

## `sources/bpf-next/tools/perf/util/sharded_mutex.c`
- Purpose: allocates and destroys a pool of mutexes indexed by hash rather than storing one mutex per object.
- Important symbols/config: `sharded_mutex__new()` rounds requested shard count up to a power of two and initializes all mutexes; `sharded_mutex__delete()` destroys each mutex then frees the flexible-array object.
- Dependencies: `sharded_mutex.h`, `malloc/free`, and underlying `mutex_init` / `mutex_destroy`.
- Integration role: low-memory locking primitive for data structures that can tolerate lock collisions by hashing objects into a shared mutex array.
- Risks: collisions serialize unrelated objects; `num_shards == 0` still yields a single shard because the round-up loop leaves `bits == 0`; no null guard in delete.
- Study notes: the allocation pattern depends on the header’s flexible array member layout; actual shard selection happens in the inline helper from the header.

## `sources/bpf-next/tools/perf/util/sharded_mutex.h`
- Purpose: declares the sharded mutex abstraction and its hash-to-lock lookup helper.
- Important symbols/config: `struct sharded_mutex { unsigned int cap_bits; struct mutex mutexes[]; }`; `sharded_mutex__get_mutex()` uses `hash_bits(hash, sm->cap_bits)` to choose a shard.
- Dependencies: `mutex.h` for lock type and `hashmap.h` for `hash_bits`.
- Integration role: exposes a compact synchronization API to callers that already have a stable hash value for the protected object.
- Risks: correctness depends on callers using a well-distributed/stable hash; choosing too few shards increases contention; `cap_bits` encodes capacity indirectly, so external code must not assume arbitrary array lengths.
- Study notes: the header comment is the main contract: this is a memory/performance tradeoff, not a semantic equivalent of per-object locking.

## `sources/bpf-next/tools/perf/util/sideband_evlist.c`
- Purpose: manages a side-band `evlist` whose events are read asynchronously on a polling thread and dispatched to per-evsel callbacks.
- Important symbols/config: `evlist__add_sb_event()`, `evlist__set_cb()`, `evlist__start_sb_thread()`, `evlist__stop_sb_thread()`, and the worker `perf_evlist__poll_thread()`.
- Dependencies: perf event-list/mmap APIs, `pthread`, `sched.h` (`unshare(CLONE_FS)`), `perf_can_sample_identifier()`, and event-to-evsel resolution helpers.
- Integration role: creates/open/enables side-band events, mmaps their buffers, then drains them in a background thread so clients can react to metadata-like events without mixing them into the main session flow.
- Risks: start-up failure paths call `evlist__delete(evlist)` internally, which can leave the caller with a stale pointer if it still assumes ownership; callbacks run on the poll thread and must be thread-safe; `unshare(CLONE_FS)` is attempted without error handling; the code forces `sample_id_all` and watermark settings on events.
- Study notes: side-band dispatch is per-evsel via `evsel->side_band.cb`; when multiple entries exist, sample identifier support is configured so the thread can map incoming records back to the right evsel.

## `sources/bpf-next/tools/perf/util/smt.c`
- Purpose: determines whether SMT is enabled and whether a system-wide CPU selection is effectively “core-wide”.
- Important symbols/config: `smt_on()` caches one-time detection; `core_wide()` requires system-wide capture and either SMT-off or full sibling coverage via topology checks.
- Dependencies: sysfs helper `sysfs__read_int`, CPU topology helpers `cpu_topology__smt_on`, `cpu_topology__core_wide`, and `online_topology()`.
- Integration role: informs perf decisions that depend on whether recording covers all SMT siblings of a core.
- Risks: `smt_on()` caches forever, so runtime SMT toggles after first call are ignored; fallback behavior depends on topology data quality when sysfs is unavailable.
- Study notes: the logic is intentionally cheap after first use; `core_wide()` is conservative and bails out immediately for non-system-wide sessions.

## `sources/bpf-next/tools/perf/util/smt.h`
- Purpose: declares the SMT/core-wide helpers and documents their intended semantics.
- Important symbols/config: `bool smt_on(void);` and `bool core_wide(bool system_wide, const char *user_requested_cpu_list);`.
- Dependencies: none beyond basic boolean type from included compilation context.
- Integration role: lightweight public interface for code that needs topology-aware recording decisions without depending directly on sysfs/topology internals.
- Risks: interface is simple but hides caching and topology assumptions from callers; CPU-list interpretation is delegated entirely to the implementation helpers.
- Study notes: comments here match the `smt.c` behavior closely, so this header is a good quick reference before reading the implementation.
