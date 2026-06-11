## `sources/systemtap/runtime/linux/runtime.h`
- Central Linux runtime umbrella header for the generated SystemTap kernel module. It pulls in kernel headers, compatibility shims, runtime source fragments (`alloc.c`, `copy.c`, `sym.c`, `stat.c`, optional `task_finder.c`, `perf.c`, `unwind.c`), and declares module init/exit plumbing.
- Important compatibility/config points: `strlcpy` fallback for Linux 6.8+, `set_fs()` replacement macros (`STP_KERNEL_DS`, `STP_USER_DS`), `fallthrough`, `clamp`, hlist wrapper macros, `preempt_enable_no_resched`, `rcu_dereference_sched`, privilege helpers, and many `kallsyms_*` fallback pointers for unexported kernel symbols.
- Integration role: this file effectively assembles the runtime binary by `#include`-ing `.c` fragments and exposing common globals like `systemtap_wq`, `stap_hash_seed`, `_stp_transport_failures`, `_stp_seq`, and module lifecycle functions `stap_init_module` / `stap_cleanup_module`.
- IBT handling is notable: `ibt_save`, `ibt_restore`, `ibt_wrapper`, and `void_ibt_wrapper` temporarily disable Intel IBT around indirect calls into resolved kernel symbols, which is ABI-sensitive on newer x86 kernels.
- Risks/study notes: very macro-heavy and version-gated; behavior depends on many `STAPCONF_*` defines. Because it directly includes implementation files, symbol visibility and compile order matter. The many `kallsyms_*` fallbacks signal frequent reliance on internal kernel ABI details.

## `sources/systemtap/runtime/linux/runtime_context.h`
- Manages per-CPU `struct context *` storage used by probe handlers. Allocation happens once for currently online CPUs; later hotplugged CPUs are intentionally ignored.
- Key symbols: `_stp_contexts_busy_ctr`, `DEFINE_PER_CPU(struct context *, contexts)`, `_stp_runtime_contexts_alloc/free`, `_stp_runtime_entryfn_get_context/put_context`, and `_stp_runtime_context_wait`.
- Locking model: preemption is disabled before per-CPU lookup; `_stp_contexts_busy_ctr` guards teardown vs. readers, while each context’s `busy` atomic prevents concurrent reuse of one CPU context.
- Integration role: entry paths acquire a context via `_stp_runtime_entryfn_get_context()`, and shutdown waits until all contexts become idle before freeing per-CPU allocations.
- Risks/study notes: online-only allocation means CPU hotplug after init yields `NULL` context and silently drops work. Shutdown can livelock on stuck contexts; optional `STAP_OVERRIDE_STUCK_CONTEXT` breaks safety to force unload after 10 seconds.

## `sources/systemtap/runtime/linux/runtime_defines.h`
- Minimal runtime config header; currently only includes `<linux/gfp.h>`.
- Likely exists to provide a stable place for generated/runtime-wide kernel allocation flag definitions.
- Integration role is trivial but build-relevant: any code depending on GFP constants can include this header without deeper Linux includes.
- Study note: no logic here; importance is contractual rather than behavioral.

## `sources/systemtap/runtime/linux/stap-hw-breakpoint.h`
- Utility layer for hardware breakpoint/watchpoint registration using perf/hw_breakpoint APIs.
- Core data structure: `struct stap_hwbkpt_probe`, which records kernel/user target class, registration state, access type, length, optional symbol, absolute address, and owning `stap_probe`.
- `stap_hwbkpt_init()` initializes `perf_event_attr` entries, resolves symbols via `kallsyms_lookup_name`, normalizes byte lengths to `HW_BREAKPOINT_LEN_*`, and registers kernel or user breakpoints depending on `STAPCONF_HW_BREAKPOINT_CONTEXT`.
- `stap_hwbkpt_exit()` cleanly unregisters successful registrations, distinguishing `unregister_wide_hw_breakpoint` vs `unregister_hw_breakpoint`.
- Risks/study notes: error reporting uses `rc` in some registration-failure messages without updating it from `IS_ERR`, so logs may be misleading. User registration depends on `_stp_target/_stp_orig_target` and current target task liveness.

## `sources/systemtap/runtime/linux/stap_fs.h`
- Filesystem/mount-namespace helper layer, mainly for resolving paths in the traced process’s mount namespace.
- Key globals: `_stp_target_mnt_ns_fd`, `_stp_orig_mnt_ns_fd`, `_stp_fs_struct_unshared`. `has_set_mnt_ns()` caches whether required internal namespace symbols were resolved via `kallsyms_*`.
- `stap_set_mnt_ns()` implements an in-kernel `setns`-like mount namespace switch when `STAPCONF_NSSET_COMPLETE` is available, using internal namespace helpers and IBT wrappers.
- `stap_switch_to_target_mnt_ns_if_needed()` / `stap_switch_to_orig_mnt_ns_if_needed()` bracket namespace-sensitive work; `stap_real_path()` resolves symlinks with `kern_path` + `d_path` and returns a newly allocated canonical path only when it differs from input.
- Risks/study notes: namespace switching mutates thread-local fs/ns state and depends on fragile internal kernel APIs. `stap_real_path()` only returns a non-`NULL` string when a symlink/canonicalization changed the pathname; callers must handle three states: `NULL`, valid pointer, or `ERR_PTR`.

## `sources/systemtap/runtime/linux/stap_mmap_lock.h`
- Tiny compatibility shim for the `mmap_lock` API rename introduced around Linux 5.8.
- If `STAPCONF_MMAP_LOCK` is absent, it aliases `mmap_read_lock/trylock/unlock` to older `mm->mmap_sem` operations.
- Integration role: lets higher-level VMA walkers use the new naming regardless of kernel version.
- Study note: write locking is not wrapped here; only read-side helpers are provided.

## `sources/systemtap/runtime/linux/stat_runtime.h`
- Runtime support for per-CPU statistical accumulators. Defines `Stat` as a heap object containing histogram metadata, an aggregate `stat_data *`, and per-CPU `stat_data`.
- `_stp_stat_alloc()` allocates the wrapper, aggregate buffer, and per-CPU area; `_stp_stat_free()` reverses it.
- CPU access macros are RT-aware: `STAT_GET_CPU()` uses `raw_smp_processor_id()` on PREEMPT_RT kernels, otherwise `smp_processor_id()`.
- Integration role: backs statistics/maps code that needs fast per-CPU collection plus aggregate reads.
- Risks/study notes: no locking here (`STAT_LOCK/UNLOCK` are no-ops), so callers must rely on per-CPU isolation or external synchronization.

## `sources/systemtap/runtime/linux/stp_tls.h`
- Declares minimal TLS layout types needed to inspect glibc-style thread-local storage on Linux: `struct tcbhead`, `struct dtv_pointer`, and `union dtv`.
- Purpose is ABI description, not active logic: the thread pointer points to `tcbhead`, whose `dtv` references TLS blocks for the executable and DSOs.
- Integration role: supports runtime code that decodes user TLS layout directly.
- Risks/study notes: this is architecture/libc-layout sensitive. Comments explicitly cite redacted glibc headers, so correctness depends on matching the expected userspace ABI.

## `sources/systemtap/runtime/linux/stp_tracepoint.c`
- Implements a compatibility layer for kernel tracepoint registration when direct string-based helpers are unavailable.
- Maintains a hash table `tracepoint_table` of `tracepoint_entry` objects keyed by tracepoint name, each holding a live `struct tracepoint *`, a refcount, and a list of registered `(func,data)` probes.
- Public entry points: `stp_tracepoint_probe_register()` and `_unregister()`. Startup/shutdown: `stp_tracepoint_init()` enumerates built-in tracepoints and registers a module notifier; `stp_tracepoint_exit()` unregisters and sanity-checks table emptiness.
- Module integration: notifier callbacks `stp_tracepoint_coming/going` dynamically attach/detach stored probe callbacks as modules with tracepoints load and unload.
- Risks/study notes: refcount tracks both name-table residency and live tracepoint presence, so correctness depends on balanced updates across multiple paths. Duplicate tracepoint names across modules are only logged.

## `sources/systemtap/runtime/linux/stp_tracepoint.h`
- Front-end macro layer hiding kernel tracepoint callback ABI differences.
- Main knobs: `STAPCONF_TRACEPOINT_HAS_DATA` and `STAPCONF_TRACEPOINT_STRINGS`. Depending on config, `STP_TRACE_ENTER`, `STP_TRACE_REGISTER`, and `STP_TRACE_UNREGISTER` either use direct kernel helpers or the local `stp_tracepoint_probe_register()` indirection.
- Includes type-checked wrappers via `check_trace_callback_type_##name(fn)` when using string-indirect registration.
- Integration role: generated probe code can register tracepoint handlers uniformly across old/new kernels.
- Study note: defines `intptr_t` as `long` locally, which is a small but visible portability assumption.

## `sources/systemtap/runtime/linux/syscalls-common.h`
- Shared declarations for syscall value-to-string lookup helpers.
- Defines `_stp_val_array { long val; char *name; }` and macro `V(a)` for building constant lookup tables.
- Declares `_stp_lookup_str2`, `_stp_lookup_str`, `_stp_lookup_or_str2`, `_stp_lookup_or_str` but does not define them here.
- Integration role: common interface for syscall decoders and pretty-printers elsewhere in the runtime.
- Study note: header is interface-only; actual matching/base-format behavior is outside the provided snippet.

## `sources/systemtap/runtime/linux/task_finder.c`
- Thin gating wrapper for process/task tracking support.
- If `HAVE_TASK_FINDER` is defined, it includes `task_finder2.c`; otherwise it hard-errors unless stubs are selected via the surrounding runtime include logic.
- Integration role: compile-time selection point between real process tracking and failure stubs.
- Study note: nearly all behavior lives in `task_finder2.c` or `task_finder_stubs.c`.

## `sources/systemtap/runtime/linux/task_finder2.c`
- Main process-tracking engine built on `stp_utrace.c`, syscall hooks, VMA inspection, and deferred `task_work`.
- Central type is `struct stap_task_finder_target`: identifies a target by pid, procname, or build-id and carries callbacks for process lifecycle plus `mmap`, `munmap`, and `mprotect`.
- Major subsystems: target registration/deduplication (`stap_register_task_finder_target`), utrace attach/detach helpers, callback fanout, build-id verification, deferred task_work queueing, syscall entry/exit tracking for mapping changes, startup enumeration (`stap_start_task_finder`), post-init “poke” pass, and shutdown (`stap_stop_task_finder`).
- Integration role: this is the bridge that lets user-space probes, mmap-aware uprobes, and process begin/end hooks track relevant tasks dynamically and safely across clone/exec/death.
- Risks/study notes: very stateful and concurrency-heavy. It mixes RCU, task locks, mmap locks, atomic state, spinlocks, mutexless target list mutation assumptions, and deferred work to avoid sleeping in tracepoint/RCU contexts. Build-id matching for shared libraries is intentionally delayed to quiesced process context.

## `sources/systemtap/runtime/linux/task_finder_map.c`
- Small hashed cache used by task_finder syscall hooks to remember syscall entry arguments until syscall exit.
- Core structure: `struct __stp_tf_map_entry` keyed by `pid`, storing `syscall_no` and three arguments plus a `usage` count.
- Uses a fixed-size free list (`TASK_FINDER_MAP_ENTRY_ITEMS`, default 100) and a small hash table protected by `__stp_tf_map_lock` RW lock.
- Publicly used helpers: initialization, lookup by current task, add-or-bump on syscall entry, and usage-counted removal on exit/worker completion.
- Risks/study notes: fixed pool means overflow returns `-ENOMEM` and drops tracking. `__stp_tf_get_map_entry()` returns a pointer after releasing the read lock; safety depends on callers’ usage-count protocol and serialized add/remove patterns.

## `sources/systemtap/runtime/linux/task_finder_stubs.c`
- No-op fallback when process tracking/utrace-style functionality is unavailable.
- Re-declares `struct stap_task_finder_target` and callback typedefs with a reduced field set, then provides stubbed `stap_register_task_finder_target`, `stap_start_task_finder`, `stap_task_finder_post_init`, and `stap_stop_task_finder`.
- Behavior is intentionally degraded: registration/start emit warnings or errors but return success-like values so the module still builds and loads.
- Integration role: keeps the runtime linkable on kernels lacking required tracing infrastructure.
- Risks/study notes: callers may think registration succeeded; runtime behavior fails later by silently ignoring callbacks.

## `sources/systemtap/runtime/linux/task_work_compatibility.h`
- Compatibility layer for old vs new Linux `task_work` API shapes.
- If `STAPCONF_TASK_WORK_STRUCT` is set, `stp_init_task_work()` calls `init_task_work(twork, func, NULL)`; otherwise it aliases `task_work` to `callback_head` and uses the newer 2-argument initializer.
- Defines `TWA_RESUME` fallback as `true` if absent.
- Integration role: normalizes task_work usage for the deferred workers in task_finder and related code.
- Study note: structure-name aliasing is invasive but localized to this compatibility header.

## `sources/systemtap/runtime/linux/timer.c`
- Implements high-resolution timer helpers for `struct stap_hrtimer_probe`.
- `_stp_hrtimer_init()` caches timer resolution; `_stp_hrtimer_get_interval()` computes the next interval with optional random jitter; `_stp_hrtimer_update()` advances the expiration; `_stp_hrtimer_start/create/cancel/delete()` wrap kernel hrtimer APIs.
- Randomization uses `get_random_bytes` and `_stp_mod64`; interval is clamped to at least `stap_hrtimer_resolution`.
- Integration role: backs probe types that fire periodically in kernel context.
- Risks/study notes: jitter arithmetic mixes signed/unsigned values carefully but densely; older-kernel API differences are mostly hidden in `timer.h`.

## `sources/systemtap/runtime/linux/timer.h`
- Declares the portable hrtimer probe structure and setup macros.
- Important symbols: `stap_hrtimer_resolution`, `struct stap_hrtimer_probe`, `hrtimer_return_t` compatibility typedef, `hrtimer_get_expires`/`set_expires` fallbacks, `HRTIMER_MODE_REL` rename shim, and `STP_HRTIMER_SETUP`.
- Integration role: ABI layer between runtime code and changing kernel hrtimer interfaces.
- Study note: stores probe metadata (`const struct stap_probe *probe`, interval, randomness, enabled flag) alongside the kernel timer object.

## `sources/systemtap/runtime/linux/timer_compatibility.h`
- Compatibility wrapper for pre/post Linux 4.15 classic timer APIs.
- Defines `stp_timer_callback_parameter_t` as either `struct timer_list *` or `unsigned long`, and emulates `timer_setup()` on old kernels with `init_timer`, `.function`, and `.data`.
- Integration role: lets timer callback code use the new setup idiom even on old kernels.
- Risks/study notes: emulated `timer_setup` rejects nonzero flags via `BUILD_BUG_ON_ZERO`, so newer flagful behaviors are intentionally unsupported.

## `sources/systemtap/runtime/linux/uprobes-common.c`
- Legacy/process-centric uprobe management tied to task_finder callbacks and per-process mappings.
- Main routines: `stap_uprobe_change_plus` registers uprobes/uretprobes for matching mappings, `stap_uprobe_change_semaphore_plus` updates SDT semaphores in writable mappings, and `stap_uprobe_change_minus` tears down mappings with `unmap_uprobe`/`unmap_uretprobe`.
- Callback glue: `stap_uprobe_process_found`, `stap_uprobe_mmap_found`, `stap_uprobe_munmap_found`, and `stap_uprobe_process_munmap` adapt task_finder events to uprobe lifecycle.
- Integration role: older style user-process probe tracking keyed by `stap_uprobe_tf` plus `stap_uprobe_specs`/`stap_uprobes`.
- Risks/study notes: heavy reliance on global arrays and linear scans (`MAXUPROBES`, spec arrays). Some slot-state handling (`spec_index == -1/-2`) is subtle and API-version dependent.

## `sources/systemtap/runtime/linux/uprobes-common.h`
- Shared type declarations for the legacy uprobe subsystem.
- Defines `struct stap_uprobe`, `struct stap_uprobe_tf`, and `struct stap_uprobe_spec`, including SDT semaphore offsets, perf counter associations, and owning `stap_probe`.
- Declares the task_finder callback entry points implemented in `uprobes-common.c`.
- Integration role: contract between generated probe metadata and the legacy process-based uprobe runtime.
- Study note: `tfi` indexes into a separate finder array, so array order is part of the ABI between generated code and runtime.

## `sources/systemtap/runtime/linux/uprobes-inode.c`
- Inode-based uprobe runtime (“STAPIU”), which tracks probes per target file inode rather than per-process virtual address.
- Core types: `stapiu_instance` (registered kernel uprobe consumer for an inode), `stapiu_process` (per-process mapping/base info for filtering and SDT semaphores), and `stapiu_consumer` (one logical probe family with finder criteria, inode/path/build-id matching, offsets, lists, locks, perf counters, and probe metadata).
- Key paths: prehandler/retprehandler dispatch into `stapiu_probe_handler`; `stapiu_register/unregister`; semaphore reads/writes via `__access_process_vm_noflush`; early registration in `stapiu_init`; consumer refresh/exit; task_finder-backed `process_found`, `mmap_found`, `munmap_found`, and `process_munmap`.
- Integration role: newer, more scalable user-probe model that registers against files early, then filters hits by process membership/build-id/mapping state.
- Risks/study notes: matching shared-library mappings is tricky; comments document multi-mmap `dlopen()` behavior and why build-id/name validation is memoized through `process_list`. Filtering in probe-hit fast path still uses linear process-list scans.

## `sources/systemtap/runtime/loc2c-runtime.h`
- Architecture-dependent support macros used by translator-generated DWARF/location-expression code.
- Provides generic helpers (`op_abs`, `fetch_bitfield`, `store_bitfield`, `dwarf_div_op`, `dwarf_mod_op`) and a large set of `pt_dwarf_register_*` mappings from DWARF register numbers to `struct pt_regs` fields across x86, ia64, powerpc, mips, riscv, arm64, arm, and s390.
- Fault handling is standardized through `DEREF_FAULT`, `STORE_DEREF_FAULT`, and `CATCH_DEREF_FAULT`, with optional suppression under `STP_SKIP_BADVARS`.
- Integration role: generated probe code can evaluate location expressions and fetch/store registers without embedding arch-specific logic itself.
- Risks/study notes: extremely ABI-sensitive. Some registers are read via inline asm (xmm/v registers), and many macros assume exact kernel `pt_regs` layouts and trap semantics.

## `sources/systemtap/runtime/map-gen.c`
- Macro template that generates concrete map implementations for combinations of key arity/types and value type (`STRING`, `INT64`, `STAT`).
- Major generated pieces: typed node struct, key extraction, MurmurHash3-based hashing, constructors, set/add/get/delete/exists operations, sorting wrappers, and optional pmap generation via `pmap-gen.c`.
- Config surface is entirely preprocessor-driven: `VALUE_TYPE`, `KEY1_TYPE..KEY9_TYPE`, `MAP_DO_PMAP`, `KEY_MAPENTRIES`, `KEY_STAT_WRAP`, `KEY_HIST_TYPE`, etc.
- Integration role: code generator within the C preprocessor; included repeatedly to instantiate runtime map APIs used by translated scripts.
- Risks/study notes: correctness depends on disciplined define/undef sequencing. Hashing mixes string and int64 keys consistently, seeded by global `stap_hash_seed`. String keys/values are fixed-size and truncated at `MAP_STRING_LENGTH`.

## `sources/systemtap/runtime/map-stat.c`
- Map-side helpers for statistical values and histograms.
- Implements histogram printing and constructors for plain stats, log histograms, and linear histograms, for both regular maps and per-CPU pmaps.
- Extends node size to hold histogram buckets and initializes `map->hist` metadata (`type`, `start`, `stop`, `interval`, `buckets`) for each map or per-CPU aggregate member.
- Integration role: companion layer under `map.c` / `map-gen.c` for `STAT`-valued maps.
- Study note: pmap constructors eagerly propagate histogram configuration to every per-CPU map plus the aggregate map.

## `sources/systemtap/runtime/map.c`
- Core generic map implementation: intrusive entry lists, hash buckets, pool/free-list management, sorting, per-CPU aggregation, and primitive value update helpers.
- Key functions: iteration (`_stp_map_start`, `_stp_map_iter`, `_stp_map_iterdel`), clear, sort/sortn, `_stp_pmap_agg`, node creation/deletion, and primitive setters for int64/string/stat values.
- Integration role: the runtime engine underneath all generated map specializations from `map-gen.c`.
- Risks/study notes: no locking in this file; callers must serialize access. Wrapping behavior reuses the oldest live node when the pool is exhausted. Statistical aggregation includes explicit variance recomputation using a total-variance formula.

## `sources/systemtap/runtime/map.h`
- Public/shared map API header used by kernel and dyninst runtimes.
- Defines sizing macros (`HASHTABLESIZE`, `MAPHASHBIAS`), value-type enums (`INT64`, `STRING`, `STAT`, `END`), `key_data`, `struct map_node`, `struct map_root`, `MAP`/`PMAP`, callback typedefs, and `foreach`.
- Pulls in environment-specific list/runtime backends via `linux/map_list.h` or `dyninst/map_list.h`, then `linux/map_runtime.h` or `dyninst/map_runtime.h`.
- Integration role: structural ABI for all runtime associative-array code.
- Study note: `struct map_root` stores hash table heads as a flexible array member with `__counted_by(hash_table_size)`, which is relevant for newer compiler/kernel bounds tooling.

## `sources/systemtap/runtime/mempool.c`
- Simple preallocated memory-pool implementation for fixed-size buffers.
- Pool object `_stp_mempool_t` tracks free list, object count, object size, and spinlock; each allocation is wrapped in `_stp_mem_buffer`, which stores back-pointer metadata.
- Operations: `_stp_mempool_init`, `_stp_mempool_destroy`, `_stp_mempool_alloc`, `_stp_mempool_free`.
- Integration role: provides bounded, non-sleeping buffer allocation for runtime paths that cannot rely on general allocators.
- Risks/study notes: allocations are backed by `_stp_vzalloc`, so initialization may sleep; only subsequent alloc/free are cheap. `_stp_mempool_alloc` explicitly tolerates `NULL` pool for early-call scenarios.

## `sources/systemtap/runtime/namespaces.h`
- Thin dispatcher header selecting namespace helpers for kernel or dyninst runtimes.
- Includes `linux/namespaces.h` under `__KERNEL__` and `dyninst/namespaces.h` under `__DYNINST__`.
- Integration role: common include point for namespace-related abstractions across runtime targets.
- Study note: no behavior here; significance is in choosing the correct specialization.
