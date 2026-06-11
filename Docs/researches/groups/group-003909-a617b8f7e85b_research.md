## `sources/bpf-next/kernel/cgroup/cpuset.c`
- Purpose: main cpuset controller implementation for CPU and NUMA-memory placement, covering cgroup v1/v2 behavior, partition roots, task migration, scheduler-domain rebuilds, and hotplug reconciliation.
- Important symbols/configuration: static keys `cpusets_pre_enable_key`, `cpusets_enabled_key`, `cpusets_insane_config_key`; global locks `cpuset_top_mutex`, `cpuset_mutex`, `callback_lock`; global state `top_cpuset`, `subpartitions_cpus`, `isolated_cpus`, `force_sd_rebuild`; partition states `PRS_*`; exported control-file tables `dfl_files` and subsystem descriptor `cpuset_cgrp_subsys`.
- Core flows: `update_cpumask()`, `update_exclusive_cpumask()`, `update_nodemask()`, and `update_prstate()` validate a trial cpuset, mutate configured masks/flags, then propagate effective masks through `update_cpumasks_hier()` / `update_nodemasks_hier()`. Partition-specific CPU accounting is split between local helpers (`update_parent_effective_cpumask()`) and remote helpers (`remote_partition_enable()`, `remote_cpus_update()`, `remote_partition_disable()`).
- Dependencies: cgroup core iteration/hooks, scheduler affinity APIs, sched-domain partitioning, SCHED_DEADLINE root-domain accounting, housekeeping/isolation APIs, CPU/memory hotplug, mempolicy rebinding, workqueues, RCU, security hooks, task_work.
- Integration role: owns `cpus`, `mems`, `cpus.partition`, `cpus.exclusive`, and effective/debug files; participates in cgroup lifecycle (`css_alloc/online/offline/killed/free`, attach/fork callbacks); keeps scheduler and housekeeping masks aligned with cpuset topology.
- Risks: locking is subtle and explicitly ordered; hotplug paths can invalidate masks mid-update; root/top-cpuset has many special cases; partition validity and `prs_err` transitions are easy to regress; static temp storage in some paths relies on `cpuset_mutex`; `rebuild_sched_domains_locked()` defensively aborts if offline CPUs leak into domain masks because that can panic.
- Study notes: keep separate the user-requested masks (`cpus_allowed`, `mems_allowed`, `exclusive_cpus`) from effective masks; v2 partition semantics are central, especially local vs remote partitions and housekeeping conflicts; `top_cpuset` tracks `cpu_active_mask` rather than `cpu_online_mask`.

## `sources/bpf-next/kernel/cgroup/debug.c`
- Purpose: unstable debugging controller for inspecting cgroup core internals rather than enforcing policy.
- Important symbols/configuration: `debug_css_alloc()`, `debug_taskcount_read()`, `current_css_set_read()`, `cgroup_css_links_read()`, `cgroup_subsys_states_read()`, `cgroup_masks_read()`, `releasable_read()`, `debug_legacy_files`, `debug_files`, `debug_cgrp_subsys`, `enable_debug_cgroup()`.
- Dependencies: cgroup internal objects (`css_set`, `cgrp_cset_link`, subsystem arrays), `css_set_lock`, kernfs live locking, seq_file printing, refcount helpers.
- Integration role: exposes read-only introspection files for current task css_set membership, css links, subsystem-state inventory, subtree-control masks, and task counts; on v2 it is only enabled via `enable_debug_cgroup()` and marked `implicit_on_dfl`.
- Risks: outputs rely on internal locking discipline and can be large on busy systems; pointer exposure is guarded by `%pK` but still debug-oriented; names differ between legacy and v2 files (`cgroup_css_links` vs `css_links`, etc.).
- Study notes: this file is useful for understanding cgroup core relationships, especially how `css_set` refcounts differ from task counts and how threaded css_sets are represented.

## `sources/bpf-next/kernel/cgroup/dmem.c`
- Purpose: controller for device-memory (“dmem”) capacity and per-cgroup min/low/max protection, modeled around per-region accounting.
- Important symbols/configuration: region object `struct dmem_cgroup_region`, per-cgroup state `struct dmemcg_state`, per-region-per-cgroup pool `struct dmem_cgroup_pool_state`; global registry `dmem_cgroup_regions` protected by `dmemcg_lock`; charge APIs `dmem_cgroup_try_charge()`, `dmem_cgroup_uncharge()`, region lifecycle APIs `dmem_cgroup_register_region()` / `dmem_cgroup_unregister_region()`, cftypes `capacity/current/min/low/max`, subsystem `dmem_cgrp_subsys`.
- Dependencies: cgroup core CSS lifecycle, page-counter infrastructure for hierarchical limits/protection, RCU list traversal, refcount/kref for lifetime management, kernel parsers (`memparse`), seq_file/kernfs I/O.
- Integration role: external device-memory producers register named regions, then charge current task’s dmem cgroup through exported APIs; userspace manages policy through cgroup files.
- Risks: lifetime is intricate because regions and pools are jointly protected by RCU, `kref`, and pool refs; pools may be lazily created up the hierarchy and later “initialized” in a second pass; unregister must prevent new pool creation via `unregistered`; write paths parse multi-line `<region> <limit>` input and fail hard on unknown region names.
- Study notes: unlike simple counters, this controller uses `page_counter_calculate_protection()` to support eviction decisions via `dmem_cgroup_state_evict_valuable()`; “current cgroup” references are intentionally transferred across successful charge paths.

## `sources/bpf-next/kernel/cgroup/freezer.c`
- Purpose: cgroup v2 freezer implementation that tracks requested freeze state, effective inherited freeze state, and actual frozen completion.
- Important symbols/configuration: `cgroup_update_frozen_flag()`, `cgroup_propagate_frozen()`, `cgroup_update_frozen()`, task hooks `cgroup_enter_frozen()` / `cgroup_leave_frozen()`, state transition helpers `cgroup_do_freeze()` and `cgroup_freeze()`, migration hook `cgroup_freezer_migrate_task()`.
- Dependencies: default-hierarchy cgroup flags/counters, `css_set_lock`, `cgroup_mutex`, task job control (`JOBCTL_TRAP_FREEZE`), signal wakeups, tracepoints in `trace/events/cgroup.h`, `ktime_get_ns()`.
- Integration role: used by cgroup core to freeze/unfreeze descendant tasks, maintain `events_file` notifications, and propagate frozen completion upward once all descendant tasks are frozen or stopped.
- Risks: correctness depends on synchronizing task state changes with cgroup counters under `css_set_lock`; empty leaf cgroups and descendant-only transitions require explicit post-iteration revisits; kernel threads are intentionally ignored.
- Study notes: distinguish `freezer.freeze`/`e_freeze` request propagation from `CGRP_FREEZE`/`CGRP_FROZEN` flags; the code tracks time spent frozen with `freeze_start_nsec` / `frozen_nsec`.

## `sources/bpf-next/kernel/cgroup/legacy_freezer.c`
- Purpose: legacy cgroup v1 freezer controller, separate from the v2 freezer model and explicitly described as imperfect.
- Important symbols/configuration: `enum freezer_state_flags`, `struct freezer`, `freezer_mutex`, lifecycle hooks `freezer_css_online()/offline()/free()`, migration/fork hooks `freezer_attach()` and `freezer_fork()`, lazy state completion `update_if_frozen()`, recursive state change `freezer_change_state()`, interface files `state`, `self_freezing`, `parent_freezing`, subsystem `freezer_cgrp_subsys`.
- Dependencies: generic freezer APIs `freeze_task()` / `__thaw_task()`, CPU hotplug read lock, cgroup task iteration, RCU, static key `freezer_active`.
- Integration role: provides the old `freezer.state` interface and propagates parent-induced freezing via `CGROUP_FREEZING_PARENT`.
- Risks: state is updated lazily and may temporarily diverge from actual task states during migration; attach logic deliberately downgrades `FROZEN` to `FREEZING`; comments warn users toward `cgroup.freeze` on v2.
- Study notes: `CGROUP_FREEZING_SELF` vs `CGROUP_FREEZING_PARENT` is the key mental model; the root cgroup is treated as non-freezable.

## `sources/bpf-next/kernel/cgroup/misc.c`
- Purpose: generic “misc” resource controller for a small fixed enum of platform-specific resources such as SEV/TDX identifiers.
- Important symbols/configuration: resource name table `misc_res_name[]` gated by Kconfig, global root `root_cg`, host capacities `misc_res_capacity[]`, exported APIs `misc_cg_set_capacity()`, `misc_cg_try_charge()`, `misc_cg_uncharge()`, accounting helpers for watermark/events, interface files `max/current/peak/capacity/events/events.local`, subsystem `misc_cgrp_subsys`.
- Dependencies: cgroup core CSS allocation, atomic64 counters, `misc_cgroup.h`, file notifications, compile-time feature flags (`CONFIG_KVM_AMD_SEV`, `CONFIG_INTEL_TDX_HOST`).
- Integration role: lets kernel subsystems publish total machine capacity, then hierarchically charge per-cgroup usage and expose user-visible counters and limit-hit events.
- Risks: resource inventory is compile-time sparse; writes are lockless and intentionally racy with charging; events differ on v1 vs v2 depending on `CGRP_ROOT_PIDS_LOCAL_EVENTS`-style root flags; `root_cg.max` can exceed actual capacity, so enforcement depends on both configured max and host capacity.
- Study notes: this is a strict hierarchical “limits” controller with simple additive accounting, not page-counter-style protection.

## `sources/bpf-next/kernel/cgroup/namespace.c`
- Purpose: cgroup namespace creation, installation, ownership, and proc-ns plumbing.
- Important symbols/configuration: `inc_cgroup_namespaces()` / `dec_cgroup_namespaces()`, `alloc_cgroup_ns()`, exported `free_cgroup_ns()`, `copy_cgroup_ns()`, `cgroupns_install()`, `cgroupns_get()/put()/owner()`, `cgroupns_operations`.
- Dependencies: namespace core (`ns_common`, `nsproxy`, proc namespace ops), ucount limits, css_set pinning, namespace tree helpers, user-namespace capability checks.
- Integration role: supports `CLONE_NEWCGROUP`, ties each namespace to a snapshot `root_cset` of the creator, and registers procfs namespace operations.
- Risks: `copy_cgroup_ns()` cannot take `cgroup_mutex`, so it snapshots the current `css_set` under `css_set_lock`; lifetime spans `root_cset`, `ucounts`, `user_ns`, and namespace-tree membership; installation requires CAP_SYS_ADMIN in both caller and target namespace owner.
- Study notes: a new cgroup namespace does not clone cgroup state; it records a different view root via `root_cset`.

## `sources/bpf-next/kernel/cgroup/pids.c`
- Purpose: hierarchical task-count limiting controller enforcing `fork()` failures when a cgroup or ancestor exceeds `pids.max`.
- Important symbols/configuration: `struct pids_cgroup` with `counter`, `limit`, `watermark`, event files; constants `PIDS_MAX` and `"max"`; charge paths `pids_try_charge()`, `pids_uncharge()`, migration helpers `pids_can_attach()/cancel_attach()`, fork hooks `pids_can_fork()/cancel_fork()/release()`, interface files `max/current/peak/events/events.local`, subsystem `pids_cgrp_subsys`.
- Dependencies: cgroup core attach/fork/release hooks, atomic64 accounting, task CSS lookup, root flags for event semantics.
- Integration role: lightweight process-count enforcement for both v1 and v2, with slightly different visible files and event semantics.
- Risks: attach path intentionally violates limits temporarily by using `pids_charge()`/`pids_uncharge()` to keep migration reversible; counters are hierarchical and include descendants, so organizational moves can leave `current > max`; event routing differs between legacy and default hierarchies.
- Study notes: watermark updates are intentionally racy; the root is excluded from charging loops by iterating while `parent_pids(p)` is non-NULL.

## `sources/bpf-next/kernel/cgroup/rdma.c`
- Purpose: RDMA controller providing per-cgroup, per-device limits for RDMA object classes.
- Important symbols/configuration: global `rdmacg_mutex` and `rdmacg_devices`, resource names `hca_handle` and `hca_object`, per-device-per-cgroup pool `struct rdmacg_resource_pool`, exported APIs `rdmacg_try_charge()`, `rdmacg_uncharge()`, `rdmacg_register_device()`, `rdmacg_unregister_device()`, interface files `max/current`, subsystem `rdma_cgrp_subsys`.
- Dependencies: cgroup core, driver-facing `struct rdmacg_device`, seq_file I/O, parser helpers, per-cgroup linked pools, device hotplug serialization via mutex.
- Integration role: RDMA/IB drivers register devices, then charge resources to the current cgroup; userspace can set per-device resource maxima by writing lines like `<dev> hca_handle=... hca_object=...`.
- Risks: all core operations serialize on one mutex; pool lifetime is tied to both device and cgroup lists; failed hierarchical charge must roll back partially charged ancestors; parser is strict and device names must already be registered.
- Study notes: unlike `dmem`, this controller uses integer resource slots rather than page counters and deletes unused pools when all limits are reset to `max` and usage reaches zero.

## `sources/bpf-next/kernel/cgroup/rstat.c`
- Purpose: generic recursive statistics (“rstat”) infrastructure for cgroup base stats and subsystem-specific flush callbacks, with BPF integration points.
- Important symbols/configuration: locks `rstat_base_lock` and per-subsystem `rstat_ss_lock`; per-cpu lockless backlog lists; update API `css_rstat_updated()`, flush API `css_rstat_flush()`, initialization `css_rstat_init()/exit()` and `ss_rstat_init()`, tree-build helpers `css_process_update_tree()` / `css_rstat_updated_list()`, weak BPF hook `bpf_rstat_flush()`, BTF kfunc registration, base-stat accounting helpers and `cgroup_base_stat_cputime_show()`.
- Dependencies: cgroup core CSS topology, per-cpu allocators, llist, u64_stats synchronization, scheduler CPU time accounting, BPF/BTF registration, tracepoints.
- Integration role: subsystem stats mark per-cpu updates locklessly, then flushers aggregate and propagate subtree deltas; base cgroup CPU stats are implemented on top of this mechanism.
- Risks: concurrency model is subtle: lockless per-cpu enqueue, per-subsystem flush locks, self-terminated child lists, and explicit NMI caveats for architectures lacking safe cmpxchg/percpu ops; ordering guarantees are intentionally minimal beyond child-before-parent.
- Study notes: `css_uses_rstat()` gates participation; root cgroup CPU time is synthesized directly from global cpustats instead of flushed from ancestors; BPF programs can call the exported kfuncs.

## `sources/bpf-next/kernel/compat.c`
- Purpose: 32-bit compatibility helpers on 64-bit kernels for selected syscalls and structure/bitmap translations.
- Important symbols/configuration: compat syscall implementations `sigprocmask`, `sched_setaffinity`, `sched_getaffinity`; helpers `put_compat_rusage()`, `compat_get_user_cpu_mask()`, `get_compat_sigevent()`, `compat_get_bitmap()`, `compat_put_bitmap()`, `get_compat_sigset()`.
- Dependencies: signal-set manipulation, scheduler affinity APIs, usercopy/access helpers, compat ABI types, endianness handling for `compat_sigset_t`.
- Integration role: bridges user ABI differences for compat tasks, especially CPU affinity bitmaps and signal/time/resource structures.
- Risks: bitmap translation is width- and alignment-sensitive; affinity getters reject undersized or misaligned buffers; endian-specific signal-set conversion has architecture-dependent layout assumptions.
- Study notes: `compat_get_bitmap()` / `compat_put_bitmap()` are low-level ABI building blocks reused by affinity handling; `sched_setaffinity` allocates a kernel cpumask and normalizes shorter user masks.

## `sources/bpf-next/kernel/configs.c`
- Purpose: exposes the built kernel `.config` as embedded compressed data and, when enabled, as `/proc/config.gz`.
- Important symbols/configuration: inline assembly embeds `kernel/config_data.gz` between `IKCFG_ST` / `IKCFG_ED`; proc support is gated by `CONFIG_IKCONFIG_PROC`; file ops `config_gz_proc_ops`; init/exit hooks `ikconfig_init()` / `ikconfig_cleanup()`.
- Dependencies: procfs, module init/exit, `simple_read_from_buffer()`, linker/assembler section mechanics.
- Integration role: provides a runtime path for userspace tools and scripts to retrieve the exact build configuration; comments explicitly mention `scripts/extract-ikconfig`.
- Risks: functionality is conditional on config and depends on the generated gzip blob existing at build time; proc entry creation failure aborts module init.
- Study notes: the embedded markers are for binary extraction tooling, while `/proc/config.gz` is just a direct read-only view into the same blob.
