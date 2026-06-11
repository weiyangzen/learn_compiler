## `sources/bpf-next/tools/perf/util/bpf_counter.c`
- Purpose: user-space dispatcher and implementation for perf's BPF-managed counters, covering three modes visible here: direct BPF program profiling, shared `bperf` leader/follower counters, and shared cgroup counters via external `bperf_cgrp_ops`.
- Important symbols/config: `struct bpf_counter`, `struct bpf_counter_ops`, `set_max_rlimit()`, `bperf_trigger_reading()`, `bpf_program_profiler_*`, `bperf_*`, `ATTR_MAP_SIZE`, global `filter_entry_cnt`. `bpf_counter__load()` selects ops from `target->bpf_str`, `target->use_bpf`, `cgrp_event_expanded`, and event-name matching.
- Dependencies/integration: deeply coupled to `evsel`, `evlist`, CPU/thread maps, cgroup targeting, libbpf skeletons (`bpf_prog_profiler`, `bperf_leader`, `bperf_follower`), and kernel-pinned BPF maps/links. `install_pe` wires perf-event FDs into BPF `PERF_EVENT_ARRAY` maps.
- Risks: heavy reliance on `assert()` for runtime invariants; many BPF object info calls ignore return values; `filter_entry_cnt` is file-global rather than per-evsel; leader reload pins/shared state via bpffs and `flock`, so stale IDs or incompatible pinned maps are operational failure points.
- Study notes: the long `bperf` comment is the architecture key. Read `bperf__load()` with `bperf_leader.bpf.c` and `bperf_follower.bpf.c` together; read `bpf_program_profiler__read()` with `bpf_prog_profiler.bpf.c`.

## `sources/bpf-next/tools/perf/util/bpf_counter.h`
- Purpose: public interface for perf-side BPF counter helpers.
- Important symbols/config: op typedefs, `struct bpf_counter_ops`, exported lifecycle functions (`load/enable/disable/read/destroy/install_pe`), plus shared helpers `bperf_trigger_reading()` and `set_max_rlimit()`.
- Dependencies/integration: gated by `HAVE_BPF_SKEL`; non-BPF builds get inline stubs returning success or `-EAGAIN`.
- Risks: ABI depends on `evsel` fields populated elsewhere; stub behavior means callers must tolerate silent no-op on builds without skeleton support.
- Study notes: this header defines the contract used by `bpf_counter.c` and `bpf_counter_cgroup.c`.

## `sources/bpf-next/tools/perf/util/bpf_counter_cgroup.c`
- Purpose: perf-side loader/runtime for shared BPF counters aggregated per cgroup.
- Important symbols/config: `cgrp_switch_attr` uses `PERF_COUNT_SW_CGROUP_SWITCHES`; globals `cgrp_switch` and `skel`; `setup_rodata()` sizes maps from `nr_cgroups` and event count; `test_max_events_program_load()` checks verifier headroom against `BPERF_CGROUP__MAX_EVENTS`.
- Dependencies/integration: depends on `bperf_cgroup.bpf.c`, `evlist` layout where entries are grouped by cgroup, `read_cgroup_id()`, CPU maps, and BPF test-run support for `trigger_read`.
- Risks: process-global state means one shared skeleton for all evsels; assumes `evlist_size % nr_cgroups == 0`; only `core.idx == 0` evsel performs sync/read/destroy; silent degradation if test-run unsupported (`warning`, not hard failure).
- Study notes: follow `bperf_load_program()` for the one-time setup path, especially how one physical perf event set is shared and indexed into BPF maps.

## `sources/bpf-next/tools/perf/util/bpf_ftrace.c`
- Purpose: perf ftrace latency mode backed by a BPF skeleton that measures function or tracepoint-pair latency and builds histograms/stats.
- Important symbols/config: global `skel`; `perf_ftrace__latency_prepare_bpf()`, `*_start_bpf`, `*_stop_bpf`, `*_read_bpf`, `*_cleanup_bpf`. Configures bucket sizing, CPU/task filters, and attaches either kprobe/kretprobe pair or raw tracepoint pair.
- Dependencies/integration: consumes `struct perf_ftrace`, its filter/event lists, CPU/thread maps, and `func_latency.bpf.c` maps/BSS/rodata.
- Risks: only supports exactly one function filter or exactly two events; uses global skeleton, so not multi-instance-safe; returns `/dev/null` FD purely for polling compatibility.
- Study notes: `skel->bss->min = INT64_MAX` is needed so BPF-side min tracking works; read with `func_latency.bpf.c` to map rodata flags to runtime behavior.

## `sources/bpf-next/tools/perf/util/bpf_kwork.c`
- Purpose: perf-side BPF tracing/report path for kernel work runtime or latency summaries across IRQ, softirq, and workqueue classes.
- Important symbols/config: `struct work_key`, `struct report_data`, `struct kwork_class_bpf`, per-class `load_prepare` functions selecting which BPF programs autoload; timestamp globals `ts_start/ts_end`.
- Dependencies/integration: drives `kwork_trace.bpf.c`, uses `perf_kwork` callbacks like `add_work`, and optional CPU/name filter maps.
- Risks: global `skel`; class support is hardcoded and only a subset of `kwork` classes is handled; name lookup duplicates strings from BPF maps and depends on `MAX_KWORKNAME` staying synced with BPF code.
- Study notes: the main control flow is open skeleton -> disable all autoload -> enable per selected class/report mode -> load -> populate filters -> attach -> later iterate `perf_kwork_report`.

## `sources/bpf-next/tools/perf/util/bpf_kwork_top.c`
- Purpose: perf-side BPF implementation of `kwork top`, aggregating runtime per work/task and CPU.
- Important symbols/config: local wire structs (`time_data`, `work_data`, `task_data`, `work_key`, `task_key`) must stay in sync with the BPF file; per-class autoload picks IRQ, softirq, sched.
- Dependencies/integration: uses `kwork_top.bpf.c`, `perf_kwork->add_work`, optional CPU filtering, and task metadata lookup from `kwork_top_tasks`.
- Risks: global skeleton; `perf_kwork__top_read_bpf()` leaks `data` on some early-return error paths; task name is strdup'd without explicit ownership shown here.
- Study notes: unlike `bpf_kwork.c`, this aggregates top consumers rather than summary counts/maxima.

## `sources/bpf-next/tools/perf/util/bpf_lock_contention.c`
- Purpose: user-space controller for lock contention BPF collection, filter setup, symbol/slab/cgroup enrichment, and post-processing into perf lock stats.
- Important symbols/config: global `skel`, `has_slab_iter`, `slab_hash`; helpers `check_slab_cache_iter()`, `init_numa_data()`, `account_end_timestamp()`, `lock_contention_get_name()`, `pop_owner_stack_trace()`.
- Dependencies/integration: tied to `lock_contention.bpf.c`, `lock_data.h`, machine/kernel symbol resolution, BTF, cgroup helpers, callstack filters, and perf's lock-stat RB trees.
- Risks: many feature paths are kernel/BTF dependent; uses `bpf_test_run` for metadata collection and end timestamps; some helper failures only degrade naming rather than counting, which can hide partial fidelity loss.
- Study notes: this file is mostly setup and decode logic. The hard parts are owner-stack tracking, slab iterator integration, and mapping raw BPF keys/flags back to user-facing names.

## `sources/bpf-next/tools/perf/util/bpf_off_cpu.c`
- Purpose: perf-side setup for off-CPU analysis using BPF, including both aggregated stats and direct raw sample dumping into a `bpf-output` event.
- Important symbols/config: `MAX_STACKS`, `MAX_PROC`, `OFF_CPU_TIMESTAMP`, `struct off_cpu_key`, `off_cpu_config()`, `off_cpu_start()`, `off_cpu_finish()`, `check_sched_switch_args()`, `off_cpu_write()`.
- Dependencies/integration: requires `off_cpu.bpf.c`, perf hooks (`record_start`/`record_end`), `parse_event()` for synthetic `bpf-output`, CPU/thread/cgroup filters, and sample-format assumptions via `OFFCPU_SAMPLE_TYPES`.
- Risks: global `skel`; `ntasks` sizing logic for `target->pid` looks suspicious (`if (ntasks < MAX_PROC) ntasks = MAX_PROC` forces minimum large map); writing synthetic samples assumes a constrained sample_type layout.
- Study notes: split the feature mentally into live BPF collection and post-run translation of BPF map contents into perf sample records.

## `sources/bpf-next/tools/perf/util/bpf_skel/augmented_raw_syscalls.bpf.c`
- Purpose: BPF-side augmentation of raw syscall enter/exit events by copying pointed-to user data into perf output records for `perf trace`.
- Important symbols/config: perf output map `__augmented_syscalls__`, tail-call program arrays `syscalls_sys_enter/exit`, temp payload maps, `beauty_map_enter`, PID filter map, `augment_sys_enter()`, many syscall-specific augmenters (`open`, `rename`, `perf_event_open`, `nanosleep`, etc.).
- Dependencies/integration: paired with `bpf_trace_augment.c`; depends on `vmlinux.h`, raw syscall tracepoints, tail calls, and userspace supplying beauty metadata and output-map FDs.
- Risks: verifier-sensitive pointer arithmetic and payload sizing; several sections return `1` to fall back to unaugmented output on failure, so correctness degrades silently; manual layout/alignment logic is fragile.
- Study notes: there are effectively two augmentation paths: hardcoded syscall-specific tail-call programs and generic beauty-map-driven augmentation.

## `sources/bpf-next/tools/perf/util/bpf_skel/bench_uprobe.bpf.c`
- Purpose: minimal benchmark BPF program for uprobe/uretprobe overhead measurement.
- Important symbols/config: global counters `nr_uprobes`, `nr_uretprobes`; four programs: empty and `bpf_trace_printk` variants for entry/return.
- Dependencies/integration: depends only on `vmlinux.h` and tracing macros; intended for perf bench harness elsewhere.
- Risks: `bpf_trace_printk` is intentionally slow/noisy and for benchmarking only; globals are non-percpu shared counters.
- Study notes: useful as a minimal reference for uprobe section naming and `BPF_UPROBE/BPF_URETPROBE` usage.

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_cgroup.bpf.c`
- Purpose: shared BPF program that reads a single shared perf-event set and accumulates per-cgroup counters.
- Important symbols/config: maps `events`, `cgrp_idx`, `prev_readings`, `cgrp_readings`; CO-RE handling for old/new cgroup layouts; rodata `num_events`, `num_cpus`, `use_cgroup_v2`; programs `on_cgrp_switch` and `trigger_read`.
- Dependencies/integration: driven by `bpf_counter_cgroup.c`, which sizes maps and fills `cgrp_idx`; uses cgroup ancestry to attribute counts to all matching ancestor cgroups.
- Risks: nested loops bounded by `BPERF_CGROUP__MAX_EVENTS` and `MAX_LEVELS` must stay verifier-safe; if `perf_subsys_id` detection or cgroup layout probing fails, attribution breaks.
- Study notes: key behavior is delta-based accounting from shared hardware counters, not direct per-cgroup PMU multiplexing.

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_cgroup.h`
- Purpose: tiny shared constants header for cgroup bperf.
- Important symbols/config: `BPERF_CGROUP__MAX_LEVELS` and `BPERF_CGROUP__MAX_EVENTS`.
- Dependencies/integration: included by both BPF and user-space code; comments explicitly note these constants affect verifier/code-size viability.
- Risks: increasing constants can make the BPF program unverifiable.
- Study notes: this header is effectively a sizing contract.

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_follower.bpf.c`
- Purpose: per-session follower BPF program that subscribes to shared leader deltas and accumulates counts for a selected filter scope.
- Important symbols/config: maps `diff_readings`, `accum_readings`, `filter`; globals `type`, `enabled`, `inherit`; programs `fexit_XXX`, `on_newtask`, `on_exittask`.
- Dependencies/integration: attached as `fexit` to the leader `on_switch` program by `bpf_counter.c`; filter map is populated from CPU or thread maps in userspace.
- Risks: filter deletion on task exit is lazy (`exited` flag); TGID handling is subtle and depends on `inherit`; assumes leader diff map reuse is correctly wired before load.
- Study notes: `BPERF_FILTER_TGID` uses PID keys when inheritance is disabled to avoid counting fresh children.

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_leader.bpf.c`
- Purpose: shared leader BPF program that reads shared perf events on each `sched_switch` and stores a per-CPU delta.
- Important symbols/config: maps `events`, `prev_readings`, `diff_readings`; single program `on_switch`.
- Dependencies/integration: loaded/pinned/reused by `bpf_counter.c`; follower programs reuse `diff_readings`.
- Risks: only one reading slot per CPU (`key=0` in percpu arrays) so logic assumes one metric per leader instance; read failures silently skip updates.
- Study notes: this file is intentionally minimal; all sharing semantics are built around the link and pinned map IDs managed in userspace.

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_u.h`
- Purpose: shared user/BPF definitions for bperf follower filtering.
- Important symbols/config: `enum bperf_filter_type`, `struct bperf_filter_value { accum_key, exited; }`.
- Dependencies/integration: consumed by `bperf_follower.bpf.c` and `bpf_counter.c`.
- Risks: layout must remain identical on both sides.
- Study notes: `accum_key` maps a runtime entity to a slot in `accum_readings`.

## `sources/bpf-next/tools/perf/util/bpf_skel/bpf_prog_profiler.bpf.c`
- Purpose: BPF-side profiler that measures perf-counter deltas around execution of a target BPF program via `fentry`/`fexit`.
- Important symbols/config: maps `events`, `fentry_readings`, `accum_readings`; rodata `num_cpu`; programs `fentry_XXX`, `fexit_XXX`, helper `fexit_update_maps()`.
- Dependencies/integration: loaded and retargeted from `bpf_counter.c` using the target program's BTF function name.
- Risks: only counts if `before->counter` is nonzero, so first sample is skipped by design; assumes target program supports BTF-based attach.
- Study notes: user-space installs perf-event FDs per CPU into `events`; BPF side only does local delta accumulation.

## `sources/bpf-next/tools/perf/util/bpf_skel/func_latency.bpf.c`
- Purpose: BPF histogram/stat collector for function or raw-tracepoint latency.
- Important symbols/config: maps `functime`, `cpu_filter`, `task_filter`, `latency`; globals `enabled`, `total/count/max/min`; rodata flags for filters and bucket configuration.
- Dependencies/integration: controlled entirely by `bpf_ftrace.c`.
- Risks: `task_filter` keys use low 32 bits of `bpf_get_current_pid_tgid()`; histogram bucket logic depends on synced constants with `util/ftrace.h`; nested calls/events overwrite start timestamps.
- Study notes: `update_latency()` has two bucket modes: explicit range buckets and logarithmic buckets.

## `sources/bpf-next/tools/perf/util/bpf_skel/kwork_top.bpf.c`
- Purpose: BPF implementation for `kwork top`, recording runtime by IRQ/softirq/sched work item plus task metadata.
- Important symbols/config: task storage `kwork_top_task_time`, runtime maps `kwork_top_irq_time` and `kwork_top_works`, metadata map `kwork_top_tasks`, optional CPU filter, timestamps `from_timestamp/to_timestamp`.
- Dependencies/integration: driven from `bpf_kwork_top.c`; relies on `tp_btf/sched_switch`, IRQ, and softirq tracepoints.
- Risks: per-CPU/per-task aggregation can grow to `MAX_ENTRIES`; missing cleanup of `kwork_top_irq_time` entries means long runs may retain keys; struct/layout sync with userspace is required.
- Study notes: sched time is accounted between switches using task local storage, while IRQ/softirq use explicit entry/exit maps.

## `sources/bpf-next/tools/perf/util/bpf_skel/kwork_trace.bpf.c`
- Purpose: BPF tracing program for kwork summary reports, measuring runtime or latency for IRQ, softirq, and workqueue activity.
- Important symbols/config: maps `perf_kwork_names`, `perf_kwork_time`, `perf_kwork_report`, CPU/name filters; helpers `trace_event_match()`, `do_update_*`; multiple tracepoint programs split by report mode.
- Dependencies/integration: controlled by `bpf_kwork.c`, which selects autoloaded programs by work class and report type.
- Risks: fixed `KWORK_COUNT` may cap tracked distinct work keys; name filtering is exact-prefix string compare against a single stored name; workqueue names come from `%ps`, which depends on kernel symbol formatting.
- Study notes: runtime mode tracks start/end execution, latency mode tracks raise/activate to execution-start.

## `sources/bpf-next/tools/perf/util/bpf_skel/lock_contention.bpf.c`
- Purpose: BPF-side engine for lock contention accounting, filters, callstack capture, owner tracing, slab-aware lock naming, and delayed-lock injection.
- Important symbols/config: many maps (`stacks`, `tstamp`, `tstamp_cpu`, `lock_stat`, `task_data`, `lock_syms`, filters, owner maps, slab maps, `lock_delays`); control rodata for filters and aggregation mode; programs `contention_begin`, `contention_end`, `collect_lock_syms`, `end_timestamp`, `slab_cache_iter`.
- Dependencies/integration: paired with `bpf_lock_contention.c` and `lock_data.h`; uses CO-RE, weak kfuncs (`bpf_task_from_pid`, `bpf_get_kmem_cache`), raw BTF tracepoints, and BPF iterators.
- Risks: extremely verifier- and kernel-feature-sensitive; uses many conditional code paths for old/new kernel types; concurrency updates are partly nonatomic (`max/min` comments note this).
- Study notes: understand it in layers: filter admission, timestamp capture, aggregation-key selection, optional owner tracking, then userspace post-processing.

## `sources/bpf-next/tools/perf/util/bpf_skel/lock_data.h`
- Purpose: shared struct/enum/flag definitions for lock contention BPF and userspace.
- Important symbols/config: `owner_tracing_data`, `tstamp_data`, `contention_key`, `contention_task_data`, `contention_data`, `enum lock_aggr_mode`, slab and special-lock flag definitions.
- Dependencies/integration: consumed directly by both `lock_contention.bpf.c` and `bpf_lock_contention.c`.
- Risks: bit allocations in `flags` are overloaded for lock class, slab ID, and special synthetic names.
- Study notes: `lock_addr_or_cgroup` is intentionally union-like and interpreted by aggregation mode.

## `sources/bpf-next/tools/perf/util/bpf_skel/off_cpu.bpf.c`
- Purpose: BPF-side off-CPU tracker that records schedule-out timestamps/stacks and either dumps direct perf samples above a threshold or aggregates shorter delays in a hash map.
- Important symbols/config: stack trace map `stacks`, perf output `offcpu_output`, task-storage `tstamp`, aggregate map `off_cpu`, filter maps, rodata flags (`has_cpu`, `has_task`, `has_cgroup`, `uses_tgid`, `has_prev_state`, `needs_cgroup`, `uses_cgroup_v1`), `offcpu_thresh_ns`.
- Dependencies/integration: driven by `bpf_off_cpu.c`; attached to `tp_btf/sched_switch` and `task_newtask`.
- Risks: stack capture stores both stack ID and full stack copy, increasing memory pressure; filter inheritance for TGID mode depends on `task_newtask`; only interruptible/uninterruptible sleep states are counted.
- Study notes: the direct sample-dump path and aggregate-hash path are mutually chosen by threshold.

## `sources/bpf-next/tools/perf/util/bpf_skel/perf_version.h`
- Purpose: embeds a build-time `PERF_VERSION` string into `.rodata` for metadata validation.
- Important symbols/config: `bpf_metadata_perf_version[]`.
- Dependencies/integration: included during BPF builds; comment references `tests/shell/record_bpf_metadata.sh`.
- Risks: depends on build system defining `PERF_VERSION`.
- Study notes: this is tooling metadata, not runtime logic.

## `sources/bpf-next/tools/perf/util/bpf_skel/sample-filter.h`
- Purpose: shared filter DSL definitions for BPF sample filtering.
- Important symbols/config: `MAX_FILTERS`, hash sizing macros, `enum perf_bpf_filter_op`, `enum perf_bpf_filter_term`, `struct perf_bpf_filter_entry`, `struct idx_hash_key`.
- Dependencies/integration: paired with `sample_filter.bpf.c`; terms intentionally mirror `PERF_SAMPLE_*` numbering.
- Risks: enum ordering is semantically important; comments indicate several unused slots preserved to match sample-bit positions.
- Study notes: `part` encodes subfields for compound sample terms like TID, WEIGHT, DATA_SRC.

## `sources/bpf-next/tools/perf/util/bpf_skel/sample_filter.bpf.c`
- Purpose: perf-event BPF program that evaluates a userspace-provided filter expression against perf sample data.
- Important symbols/config: maps `filters`, `event_hash`, `idx_hash`, `dropped`; rodata `use_idx_hash`; helper `perf_get_sample()` and macro `CHECK_RESULT`; main program `perf_sample_filter`.
- Dependencies/integration: relies on kernel `bpf_perf_event_data_kern` layout from `vmlinux.h` and filter entries from userspace.
- Risks: expression language is simple and order-sensitive; grouping is only OR-like within explicit groups via `GROUP_BEGIN/END`; unsupported terms return zero, which can silently affect comparisons.
- Study notes: `use_idx_hash` switches between one global filter and per-(tgid,event) filter selection.

## `sources/bpf-next/tools/perf/util/bpf_skel/syscall_summary.bpf.c`
- Purpose: BPF collector for syscall counts/errors/latency, aggregated by thread, CPU, or cgroup.
- Important symbols/config: maps `syscall_trace_map` and `syscall_stats_map`; globals `enabled`, `aggr_mode`, `use_cgroup_v2`, `perf_subsys_id`; programs `sys_enter`, `sys_exit`, `process_exit`.
- Dependencies/integration: depends on `syscall_summary.h`; uses raw BTF `sys_enter/sys_exit` and `sched_process_exit`.
- Risks: unmatched enter/exit pairs are handled only by `process_exit`; per-tid state stored in a hash may be lost under pressure; cgroup-v1 lookup depends on subsystem enum stability/CO-RE.
- Study notes: `process_exit` calling `do_exit(0)` is a cleanup path for threads that terminate mid-syscall.

## `sources/bpf-next/tools/perf/util/bpf_skel/syscall_summary.h`
- Purpose: shared key/stat structs and aggregation mode enum for syscall summary.
- Important symbols/config: `enum syscall_aggr_mode`, `struct syscall_key`, `struct syscall_stats`.
- Dependencies/integration: shared by BPF and userspace consumers.
- Risks: `cpu_or_tid` multiplexes two meanings depending on aggregation mode.
- Study notes: `squared_sum` exists to support variance/stddev computation in userspace.

## `sources/bpf-next/tools/perf/util/bpf_skel/vmlinux/vmlinux.h`
- Purpose: reduced hand-maintained `vmlinux.h` for perf tool BPF programs, containing only needed kernel/UAPI types with CO-RE annotations.
- Important symbols/config: typedef aliases, `timespec64`, cgroup/task/perf structs, tracepoint payload structs, `struct rq`, `struct kmem_cache`, `struct zone`, `struct pglist_data`.
- Dependencies/integration: included by nearly all `.bpf.c` files in this subset.
- Risks: must stay compatible with actual kernel BTF expectations; comments note why some types live here instead of individual BPF files.
- Study notes: this file is the ABI surface for these BPF tools; mismatches here can produce verifier or CO-RE relocation failures.

## `sources/bpf-next/tools/perf/util/bpf_trace_augment.c`
- Purpose: userspace controller for augmented syscall tracing BPF programs.
- Important symbols/config: global `skel` and `bpf_output`; functions to prepare/load/attach, create/setup `bpf-output`, seed PID filter map, expose tail-call map FDs, and locate programs by section title.
- Dependencies/integration: pairs with `augmented_raw_syscalls.bpf.c`; integrates with perf `evlist` and `parse_event()`.
- Risks: global singleton state; `augmented_raw_syscalls_bpf__attach()` result is not checked; assumes output evsel is last and named `__augmented_syscalls__`.
- Study notes: the main job is plumbing program arrays and perf-event-array FDs so BPF can emit augmented payloads.

## `sources/bpf-next/tools/perf/util/branch.c`
- Purpose: branch sample classification/counting and presentation helpers.
- Important symbols/config: `cross_area()`, `branch_type_count()`, `branch_new_type_name()`, `branch_type_name()`, `get_branch_type()`, `branch_type_stat_display()`, `branch_type_str()`, `branch_spec_desc()`.
- Dependencies/integration: uses branch enums from `linux/perf_event.h` and stats struct from `branch.h`.
- Risks: `branch_new_type_name()` is compile-architecture-dependent (`__aarch64__`); display percentages use totals that exclude `new_counts` in `branch_type_stat_display()` but include them in `branch_type_str()`'s gating logic.
- Study notes: area crossing stats distinguish 4K and 2M boundaries using simple address masking.

## `sources/bpf-next/tools/perf/util/branch.h`
- Purpose: branch sample data structures and inline helpers.
- Important symbols/config: `struct branch_flags` bitfield layout, `branch_info`, `branch_entry`, `branch_stack`, `perf_sample__branch_entries()`, `branch_type_stat`.
- Dependencies/integration: consumed by branch analysis code and perf sample parsing.
- Risks: bitfield layout depends on perf ABI; `perf_sample__branch_entries()` trusts `sample->no_hw_idx` to interpret variable wire format correctly.
- Study notes: `branch_to` exists in stats but is not touched in the visible `.c` file.

## `sources/bpf-next/tools/perf/util/btf.c`
- Purpose: small BTF utility to find a member by name inside a BTF type.
- Important symbols/config: `__btf_type__find_member_by_name()`.
- Dependencies/integration: uses libbpf `btf__type_by_id`, `btf_members`, `btf_vlen`, `btf__name_by_offset`.
- Risks: no null/type-kind checks before iterating members, so caller must provide a valid struct/union-like type ID.
- Study notes: this is a linear scan helper; nothing caches results.

## `sources/bpf-next/tools/perf/util/btf.h`
- Purpose: declaration header for the local BTF helper.
- Important symbols/config: forward decls for `struct btf`, `struct btf_member`, and `__btf_type__find_member_by_name()`.
- Dependencies/integration: lightweight wrapper around libbpf-facing helper code.
- Risks: include guard name lacks `_H` suffix but is consistent internally.
- Study notes: intended for util-side code, not BPF side.

## `sources/bpf-next/tools/perf/util/build-id.c`
- Purpose: build-id formatting, cache management, build-id table emission, and cache population for DSOs/kallsyms/vDSO/debug files.
- Important symbols/config: `build_id__mark_dso_hit()`, `build_id__snprintf()`, `build_id_cache__*` family, `perf_session__write_buildid_table()`, `perf_session__cache_build_ids()`, `build_id__init()`, `build_id__is_defined()`, static `no_buildid_cache`.
- Dependencies/integration: very integrated with perf session/machine/DSO infrastructure, filesystem helpers, namespaces, probe/SDT cache support, and optional debuginfod/libelf.
- Risks: many filesystem/linking paths and special cases; relative symlink construction in cache is subtle; cache validity checks only cover some DSO types; lots of operational error handling returns partial success.
- Study notes: conceptually split into three areas: formatting/read helpers, cache directory/link management, and perf-session traversal for read/write/cache actions.

## `sources/bpf-next/tools/perf/util/build-id.h`
- Purpose: public declarations and constants for build-id handling.
- Important symbols/config: sizes (`BUILD_ID_SIZE`, `SBUILD_ID_SIZE`, etc.), `struct build_id`, cache/session APIs, `buildid_dir`.
- Dependencies/integration: shared by many perf subsystems needing build-id caching or build-id table writing.
- Risks: callers must respect ownership of returned heap strings and output buffer sizing.
- Study notes: `build_id_cache__add_s()` inline wrapper just forwards optional-name/root-dir as null.

## `sources/bpf-next/tools/perf/util/cache.h`
- Purpose: small utility header for command/path helpers and environment constants.
- Important symbols/config: environment-variable names, `split_cmdline()`, `alloc_nr()`, `is_absolute_path()`, `mkpath()`.
- Dependencies/integration: generic perf utility layer; includes pager/UI and string helpers.
- Risks: `alloc_nr()` is a growth heuristic used elsewhere, not bounds-checked.
- Study notes: despite the name, this is command/path utility infrastructure rather than CPU cache logic.

## `sources/bpf-next/tools/perf/util/cacheline.c`
- Purpose: runtime discovery of cache-line size.
- Important symbols/config: `cacheline_size()` with static cached result; fallback `cache_line_size()` implementation via sysfs when `_SC_LEVEL1_DCACHE_LINESIZE` is unavailable.
- Dependencies/integration: uses `sysconf` or `sysfs__read_int`, and `pr_debug` in fallback mode.
- Risks: zero/unknown size can persist if discovery fails; no synchronization around first initialization, though benign here.
- Study notes: the sysfs fallback hardcodes CPU0 index0 coherency line size.

## `sources/bpf-next/tools/perf/util/cacheline.h`
- Purpose: cache-line helper declarations and address math.
- Important symbols/config: `cacheline_size()`, `cl_address()`, `cl_offset()`.
- Dependencies/integration: relies on runtime cache-line size; comments mention adjacent-cacheline prefetch doubling behavior.
- Risks: assumes cache-line size is power-of-two for masking math.
- Study notes: helpers are small but useful for cacheline contention/locality analysis code.

## `sources/bpf-next/tools/perf/util/call-path.c`
- Purpose: allocator and RB-tree insertion logic for context-sensitive call-path nodes.
- Important symbols/config: `call_path__init()`, `call_path_root__new/free()`, block allocator `call_path__new()`, tree insertion/find `call_path__findnew()`.
- Dependencies/integration: uses `call-path.h`, `rbtree`, and a block-list arena (`CALL_PATH_BLOCK_SIZE` chunks).
- Risks: ordering compares raw `sym` pointers then `ip`, which is fine for identity but not semantic ordering; root path is created without a parent and with null symbol/IP.
- Study notes: memory management is optimized for many small nodes by allocating fixed-size blocks and never freeing individual paths.

## `sources/bpf-next/tools/perf/util/call-path.h`
- Purpose: data model and API for call-path trees.
- Important symbols/config: `struct call_path`, `struct call_path_block`, `struct call_path_root`, block sizing macros, `call_path__findnew()`.
- Dependencies/integration: used by callgraph/db-export style code that needs stable call-path identities.
- Risks: `in_kernel` is inferred from IP threshold in the `.c` implementation, so callers must pass correct kernel-start `ks`.
- Study notes: this is a context-sensitive callgraph building block, not a generic stack container.
