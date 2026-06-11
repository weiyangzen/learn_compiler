## `sources/bpf-next/include/linux/sbitmap.h`
Purpose: scalable bitmap and waitable bitmap-queue API used for high-contention resource/tag allocation. It separates `word` and `cleared` masks per cacheline in `struct sbitmap_word`, and layers wake batching / rolling wait queues on top via `struct sbitmap_queue`.
Key symbols: `sbitmap_init_node()`, `sbitmap_get()/put()`, deferred free via `sbitmap_deferred_clear_bit()`, queue alloc/free APIs, shallow allocation, batch allocation, and wait helpers (`sbitmap_prepare_to_wait()`, `sbitmap_finish_wait()`). Dependencies are core atomic/bitops/percpu/spinlock/waitqueue facilities and `seq_file` for debug dumps.
Integration / risks / study notes: this header is heavily concurrency-sensitive; ordering comments around `sbitmap_get`, `set_current_state`, wake batching, and per-CPU `alloc_hint` matter. The “deferred clear” design means a free does not immediately clear `->word`, so users must respect paired queue clear/deferred-clear paths or risk missed availability and wakeup anomalies.

## `sources/bpf-next/include/linux/scatterlist.h`
Purpose: core scatter-gather memory descriptor API for DMA, block, and I/O subsystems. It defines `struct scatterlist`, `sg_table`, chaining semantics, DMA metadata accessors, and multiple iterator families.
Key symbols: encoded `page_link` flags (`SG_CHAIN`, `SG_END`), navigation helpers (`sg_next()`, `for_each_sg*`), page/buffer setters (`sg_set_page()`, `sg_set_buf()`, `sg_set_folio()`), DMA flag helpers, allocation/free APIs, copy helpers, and page/mapping iterators (`sg_page_iter`, `sg_mapping_iter`).
Integration / risks / study notes: low bits of `page_link` are overloaded, so direct page pointer manipulation is unsafe outside helpers. Correctness depends on mapped vs original `nents`, chain markers, and config-gated layout fields (`CONFIG_NEED_SG_DMA_LENGTH`, `CONFIG_NEED_SG_DMA_FLAGS`); misuse can break DMA unmap logic or iterator bounds.

## `sources/bpf-next/include/linux/sched.h`
Purpose: central scheduler/task header defining task state bits, core scheduler APIs, scheduling entities, and the full `struct task_struct`. It is the top-level contract between scheduler core, arch code, signals, MM, cgroups, tracing, BPF, and many optional kernel features.
Key symbols: task state macros (`TASK_*`, `set_current_state()`, `set_special_state()`), scheduling time/accounting structs (`sched_entity`, `sched_rt_entity`, `sched_dl_entity`, `sched_avg`, `sched_statistics`), task flag families (`PF_*`, `PFA_*`), affinity / migration helpers, wakeup / resched helpers, and massive config-shaped `task_struct`.
Integration / risks / study notes: this file is ABI/tooling-relevant because `task_struct` layout, `TASK_COMM_LEN`, offsets, and conditional fields are consumed by tracing/BPF/perf and generated offset code. Study locking and memory-ordering comments carefully; many inline helpers rely on specific scheduler, `pi_lock`, preemption, and wakeup barriers, and config options materially change semantics.

## `sources/bpf-next/include/linux/sched/affinity.h`
Purpose: thin wrapper header for affinity-related scheduler users. It only includes `linux/sched.h`.
Key symbols: none locally; consumers get affinity APIs from the main scheduler header.
Integration / risks / study notes: this exists as include-path organization rather than logic. Any behavioral analysis must be done in `sched.h` and implementation files, not here.

## `sources/bpf-next/include/linux/sched/autogroup.h`
Purpose: scheduler autogroup interface for creating and managing per-session task groups. It exposes attach/detach/fork/exit hooks and optional `/proc` reporting knobs.
Key symbols: `sched_autogroup_create_attach()`, `sched_autogroup_detach()`, `sched_autogroup_fork()/exit()`, and `proc_sched_autogroup_*` under `CONFIG_PROC_FS`; `root_task_group` is exposed under `CONFIG_CGROUP_SCHED`.
Integration / risks / study notes: behavior is fully config-gated, with no-op inline stubs when disabled. Callers can depend on uniform symbols without ifdefs, but must not infer functionality from successful compilation alone.

## `sources/bpf-next/include/linux/sched/clock.h`
Purpose: public scheduler clock interface above raw arch clock sources. It exposes unstable `sched_clock()` plus higher-level per-CPU/local clock helpers and stable/unstable mode hooks.
Key symbols: `sched_clock()`, `sched_clock_noinstr()`, `running_clock()`, `sched_clock_cpu()`, `cpu_clock()`, `local_clock()`, stability helpers, and IRQ-time opt-in APIs.
Integration / risks / study notes: the header explicitly warns that raw `sched_clock()` is not guaranteed monotonic or cross-CPU bounded; callers should prefer the wrapped interfaces. Semantics differ sharply under `CONFIG_HAVE_UNSTABLE_SCHED_CLOCK`, so timing-sensitive code must choose helpers intentionally.

## `sources/bpf-next/include/linux/sched/cond_resched.h`
Purpose: convenience wrapper for conditional reschedule users. It only includes `linux/sched.h`.
Key symbols: none locally; `cond_resched*()` macros/functions come from the main scheduler header.
Integration / risks / study notes: this is an include façade only. Actual semantics depend on preemption model and dynamic preemption logic in `sched.h`.

## `sources/bpf-next/include/linux/sched/coredump.h`
Purpose: small helper API around `mm_struct` dumpability state. It defines suid-dump policy constants and typed accessors over encoded `mm` flags.
Key symbols: `SUID_DUMP_*`, `__mm_flags_get_dumpable()`, `__mm_flags_set_mask_dumpable()`, `set_dumpable()`, `__get_dumpable()`, `get_dumpable()`.
Integration / risks / study notes: implementation assumes dumpable bits live in the first `mm` flags word, so it is tightly coupled to `mm_types` internals. Callers checking privilege transitions must compare against `SUID_DUMP_USER`, not treat dumpability as boolean.

## `sources/bpf-next/include/linux/sched/cpufreq.h`
Purpose: interface between scheduler utilization tracking and cpufreq governors/drivers. It lets cpufreq register per-CPU “update util” hooks and provides utility-to-frequency/perf mapping helpers.
Key symbols: `SCHED_CPUFREQ_IOWAIT`, `struct update_util_data`, `cpufreq_add_update_util_hook()`, `cpufreq_remove_update_util_hook()`, `cpufreq_this_cpu_can_update()`, `map_util_freq()`, `map_util_perf()`.
Integration / risks / study notes: almost all functionality is behind `CONFIG_CPU_FREQ`; consumers need to tolerate absence. The arithmetic helpers are simple scaling formulas and assume a sane `cap` domain from scheduler capacity tracking.

## `sources/bpf-next/include/linux/sched/cputime.h`
Purpose: task and thread-group CPU time accounting API shared by scheduler, timers, and proc/stat style users. It abstracts config-specific accounting implementations and provides inline group update helpers.
Key symbols: `task_cputime()`, `task_gtime()`, `task_cputime_scaled()`, adjusted/group accounting functions, `get_running_cputimer()`, `account_group_*()` helpers, `prev_cputime_init()`, `task_sched_runtime()`, paravirt steal-clock hooks.
Integration / risks / study notes: semantics vary significantly with `CONFIG_VIRT_CPU_ACCOUNTING_GEN`, `CONFIG_ARCH_HAS_SCALED_CPUTIME`, `CONFIG_POSIX_TIMERS`, and paravirt options. The `get_running_cputimer()` checks around `timers_active` and `tsk->sighand` show subtle exit-time consistency rules between POSIX timers and aggregated cputime.

## `sources/bpf-next/include/linux/sched/deadline.h`
Purpose: small API for SCHED_DEADLINE classification and root-domain bookkeeping. It wraps deadline-priority tests and a few deadline-entity helpers.
Key symbols: `dl_prio()`, `dl_task()`, `dl_time_before()`, `dl_add_task_root_domain()`, `dl_clear_root_domain*()`, `dl_bw_visited()`, `dl_server()`, `dl_task_of()`, `dl_is_implicit()`.
Integration / risks / study notes: `dl_task()` matches PI-boosted tasks too, so policy-vs-effective-priority distinction matters. `dl_task_of()` explicitly rejects server entities with `BUG_ON`, so callers must separate task-backed vs server deadline entities.

## `sources/bpf-next/include/linux/sched/debug.h`
Purpose: scheduler/task debugging and inspection API. It exposes task dumps, state dumps, register/stack printers, and proc-scheduler report entry points.
Key symbols: `dump_cpu_task()`, `show_state_filter()`, `show_regs()`, `show_stack()`, `sched_show_task()`, `proc_sched_show_task()`, `proc_sched_set_task()`, and `__sched` section markers.
Integration / risks / study notes: `__sched` and `__sched_text_{start,end}` are linker/annotation plumbing used for wchan filtering and scheduler text grouping. Output formats are debug-oriented and not stable ABI.

## `sources/bpf-next/include/linux/sched/ext.h`
Purpose: public/extensible scheduler-class header for `CONFIG_SCHED_CLASS_EXT`, enabling BPF-defined scheduling policies. It defines dispatch-queue IDs, queue structures, task extension state, and external diagnostics hooks.
Key symbols: public constants like `SCX_SLICE_*`, DSQ ID encoding flags, `struct scx_dispatch_q`, task/entity flags (`SCX_TASK_*`), `struct sched_ext_entity` embedded in `task_struct`, and diagnostic hooks (`sched_ext_dead()`, `print_scx_info()`).
Integration / risks / study notes: this is a major integration surface between scheduler core and BPF; field semantics around `ops_state`, `slice`, `dsq_vtime`, and reenqueue reasons are state-machine heavy. Many invariants are only documented in comments, so study queue ownership, locking domains, and config-gated cgroup interactions before changing consumers.

## `sources/bpf-next/include/linux/sched/hotplug.h`
Purpose: scheduler CPU-hotplug lifecycle interface. It declares hooks for start, activate, deactivate, and optionally drain/die stages.
Key symbols: `sched_cpu_starting()`, `sched_cpu_activate()`, `sched_cpu_deactivate()`, optional `sched_cpu_wait_empty()` and `sched_cpu_dying()`, plus `idle_task_exit()`.
Integration / risks / study notes: functions become `NULL` macros or no-ops when hotplug is absent, so callback registrants must tolerate missing stages. The header is orchestration-only; hotplug state transitions are implemented elsewhere.

## `sources/bpf-next/include/linux/sched/idle.h`
Purpose: idle-task helpers and resched polling-bit management. It defines idle state categories and architecture-aware helpers for toggling `TIF_POLLING_NRFLAG`.
Key symbols: `enum cpu_idle_type`, `wake_up_if_idle()`, `current_set_polling_and_test()`, `current_clr_polling_and_test()`, `current_clr_polling()`.
Integration / risks / study notes: memory barriers after atomic bit ops are central; comments tie them to `resched_curr()`/IPI behavior. Behavior changes depending on `TIF_POLLING_NRFLAG` and instrumented atomic bitops support, so idle loop code must use these helpers rather than open-coding flag twiddles.

## `sources/bpf-next/include/linux/sched/init.h`
Purpose: scheduler initialization prototypes. It declares early init entry points only.
Key symbols: `sched_init()` and `sched_init_smp()`.
Integration / risks / study notes: no local logic; ordering and implementation live elsewhere. This header is part of boot-time init plumbing.

## `sources/bpf-next/include/linux/sched/isolation.h`
Purpose: CPU isolation / housekeeping API for scheduler-adjacent code. It models different housekeeping domains and exposes helpers for selecting usable CPUs.
Key symbols: `enum hk_type`, `housekeeping_any_cpu()`, `housekeeping_cpumask()`, `housekeeping_enabled()`, `housekeeping_affine()`, `housekeeping_test_cpu()`, `housekeeping_update()`, `housekeeping_cpu()`, `cpu_is_isolated()`.
Integration / risks / study notes: semantics differ between boot-time isolcpus domains and stricter runtime subsets; `HK_TYPE_DOMAIN` vs `HK_TYPE_DOMAIN_BOOT` matters. Static-key fastpath means many callers see “all CPUs housekeeping” unless isolation is actually overridden.

## `sources/bpf-next/include/linux/sched/jobctl.h`
Purpose: job-control bit definitions and helpers for `task_struct->jobctl`. It centralizes stop/trap/traced/frozen flag positions and pending-mask logic.
Key symbols: `JOBCTL_*` bit positions/masks, `JOBCTL_TRAP_MASK`, `JOBCTL_PENDING_MASK`, and APIs `task_set_jobctl_pending()`, `task_clear_jobctl_trapping()`, `task_clear_jobctl_pending()`.
Integration / risks / study notes: bit layout is shared with signal/scheduler stop-state logic, so accidental reinterpretation would be dangerous. Consumers should rely on named masks rather than hardcoded bits because stop, ptrace, and freezer states overlap in subtle ways.

## `sources/bpf-next/include/linux/sched/loadavg.h`
Purpose: classic load-average constants and helpers. It exposes the global `avenrun[]` data, fixed-point parameters, and load-decay formulas.
Key symbols: `FSHIFT`, `FIXED_1`, `LOAD_FREQ`, `EXP_{1,5,15}`, `calc_load()`, `calc_load_n()`, `LOAD_INT`, `LOAD_FRAC`, `calc_global_load()`.
Integration / risks / study notes: math is fixed-point and tuned to 5-second sampling; comments explain why precision choices matter. Any user-facing reporting should use the macros instead of assuming integer load values.

## `sources/bpf-next/include/linux/sched/mm.h`
Purpose: scheduler/MM boundary header for `mm_struct` lifetime, mmap layout selection, task-mm acquisition, GFP context inheritance, memalloc scopes, and membarrier hooks. It is one of the densest cross-subsystem headers in this set.
Key symbols: refcount APIs (`mmgrab()`, `mmdrop()`, `mmget()`, `mmput()`), lazy-TLB helpers, `get_task_mm()/mm_access()`, `current_gfp_context()`, `memalloc_*_save/restore()`, `might_alloc()`, `set_active_memcg()`, `membarrier_*()` helpers, and `in_vfork()`.
Integration / risks / study notes: there are important full-barrier requirements around mm refcount drops and lazy-TLB paths, explicitly tied to membarrier and context-switch correctness. The PF-flag based GFP-scope helpers are easy to misuse if scopes are not properly restored; the header also has heavy config branching for MMU, MEMCG, RT, and membarrier support.

## `sources/bpf-next/include/linux/sched/nohz.h`
Purpose: interface between scheduler and NO_HZ / dynticks logic. It exposes idle-entry, timer-target, load-accounting, and remote wake helpers.
Key symbols: `nohz_balance_enter_idle()`, `get_nohz_timer_target()`, `calc_load_nohz_start()/remote()/stop()`, `wake_up_nohz_cpu()`.
Integration / risks / study notes: most functions compile to stubs without `CONFIG_NO_HZ_COMMON`, so callers get a stable API surface. Actual behavior affects load balancing and timer placement on tickless CPUs, but no policy logic is visible here.

## `sources/bpf-next/include/linux/sched/numa_balancing.h`
Purpose: scheduler/MM interface for automatic NUMA balancing. It defines fault classification flags, skip reasons, and task-level NUMA hooks.
Key symbols: `TNF_*`, `enum numa_vmaskip_reason`, `task_numa_fault()`, `task_numa_group_id()`, `set_numabalancing_state()`, `task_numa_free()`, `should_numa_migrate_memory()`.
Integration / risks / study notes: all real behavior is config-gated; disabled builds return conservative defaults, including always allowing migration in the stub. Fault flags encode locality/share/migration outcomes and are the visible ABI between fault sampling and scheduler placement policy.

## `sources/bpf-next/include/linux/sched/posix-timers.h`
Purpose: include wrapper for POSIX timer scheduler users. It simply re-exports `linux/posix-timers.h`.
Key symbols: none locally.
Integration / risks / study notes: semantic content lives in the included header, not here.

## `sources/bpf-next/include/linux/sched/prio.h`
Purpose: scheduler priority/nice constants and conversions. It defines the numeric ranges for deadline, RT, and normal priorities.
Key symbols: `MAX_NICE`, `MIN_NICE`, `MAX_RT_PRIO`, `MAX_DL_PRIO`, `MAX_PRIO`, `DEFAULT_PRIO`, `NICE_TO_PRIO()`, `PRIO_TO_NICE()`, `nice_to_rlimit()`, `rlimit_to_nice()`.
Integration / risks / study notes: lower numeric `prio` means higher scheduling priority, which is easy to invert mentally. The header is foundational for `task_nice()`, RT/DL tests, userspace interfaces, and any tooling interpreting scheduler priority values.

## `sources/bpf-next/include/linux/sched/rseq_api.h`
Purpose: include wrapper for restartable sequences APIs. It simply includes `linux/rseq.h`.
Key symbols: none locally.
Integration / risks / study notes: actual ABI and helper semantics are outside this file.

## `sources/bpf-next/include/linux/sched/rt.h`
Purpose: RT scheduler classification and rt-mutex scheduler hooks. It distinguishes RT vs RT-or-DL tasks and exposes priority inheritance adjustment entry points.
Key symbols: `rt_prio()`, `rt_or_dl_prio()`, `rt_task()`, `rt_or_dl_task()`, `rt_or_dl_task_policy()`, rt-mutex schedule/pre/post hooks, `rt_mutex_get_top_task()`, `rt_mutex_setprio()`, `normalize_rt_tasks()`, `RR_TIMESLICE`.
Integration / risks / study notes: effective-priority helpers include PI-boosted tasks, while policy helpers do not; callers must choose intentionally. RT mutex helpers are only meaningful with `CONFIG_RT_MUTEXES`, otherwise top-task queries collapse to `NULL`.

## `sources/bpf-next/include/linux/sched/sd_flags.h`
Purpose: declarative list of scheduler-domain flags plus meta-flags describing propagation and applicability rules. It is meant to be included multiple times under different `SD_FLAG` macro definitions.
Key symbols: metaflags `SDF_SHARED_CHILD`, `SDF_SHARED_PARENT`, `SDF_NEEDS_GROUPS`, and the `SD_*` declarations such as `SD_BALANCE_*`, `SD_WAKE_AFFINE`, `SD_SHARE_LLC`, `SD_NUMA`.
Integration / risks / study notes: this is effectively X-macro data, not a normal header. The comments are important because they encode topology propagation invariants that topology-building code depends on.

## `sources/bpf-next/include/linux/sched/signal.h`
Purpose: core signal/task-group state header tying together `task_struct`, `signal_struct`, `sighand_struct`, POSIX CPU timers, job control, and process/thread iteration helpers. It is the main signal-side companion to `sched.h`.
Key symbols: `struct sighand_struct`, `signal_struct`, `task_cputime_atomic`, many signal send/force APIs, wake/pending helpers (`signal_pending()`, `fatal_signal_pending()`, `signal_wake_up()`), sigmask restore helpers, altstack helpers, task/thread iteration macros, and rlimit/task-pid accessors.
Integration / risks / study notes: locking expectations are subtle; `sighand->siglock`, tasklist RCU rules, and jobctl interactions are all visible in comments and inline helpers. This header is rich in observable behavior, especially around pending-signal tests, stop/traced state transitions, and thread-group iteration safety.

## `sources/bpf-next/include/linux/sched/smt.h`
Purpose: SMT presence/query hooks for scheduler code. It wraps a static key indicating active SMT topology.
Key symbols: `sched_smt_present`, `sched_smt_active()`, `arch_smt_update()`.
Integration / risks / study notes: with `CONFIG_SCHED_SMT` disabled the query is a constant false. The use of a static key indicates this is performance-sensitive hotpath plumbing.

## `sources/bpf-next/include/linux/sched/stat.h`
Purpose: exported scheduler/fork counters and query helpers. It provides process/thread count interfaces and a small config probe for `CONFIG_SCHED_INFO`.
Key symbols: `total_forks`, `nr_threads`, per-CPU `process_counts`, `nr_processes()`, `nr_running()`, `single_task_running()`, `nr_iowait*()`, `sched_info_on()`, `force_schedstat_enabled()`.
Integration / risks / study notes: comments explicitly warn that most counters are unlocked and only reliable in narrow cases. Tooling should treat them as approximate snapshots unless paired with stronger synchronization elsewhere.

## `sources/bpf-next/include/linux/sched/sysctl.h`
Purpose: scheduler-related sysctl value declarations and tunable enums. It exposes hung-task timeout, NUMA balancing mode, and tunable scaling modes.
Key symbols: `sysctl_hung_task_timeout_secs`, `enum sched_tunable_scaling`, `NUMA_BALANCING_*`, `sysctl_numa_balancing_mode`.
Integration / risks / study notes: absent features are represented as constants/macros, avoiding caller ifdefs. The NUMA balancing mode values are bitmasks, not a single enum state.

## `sources/bpf-next/include/linux/sched/task.h`
Purpose: task lifetime / fork / exit interface layer. It defines `kernel_clone_args`, lifecycle entry points, task refcount helpers, task locking helpers, and init-task globals.
Key symbols: `kernel_clone_args`, `tasklist_lock`, `init_task`, `sched_fork()/sched_post_fork()/sched_dead()`, `copy_process()`, `kernel_clone()`, `kernel_thread()`, `get_task_struct()/put_task_struct()`, `task_lock()/task_unlock()`, `task_stack_vm_area()`.
Integration / risks / study notes: `put_task_struct()` always defers final free through RCU here, with comments explaining RT/PI-safety and shared `->rcu` usage constraints. `kernel_clone_args` is the key internal clone ABI; flags and optional fields here drive how new tasks are instantiated.

## `sources/bpf-next/include/linux/sched/task_flags.h`
Purpose: include wrapper for task flag users. It only includes `linux/sched.h`.
Key symbols: none locally; `PF_*` and related helpers come from `sched.h`.
Integration / risks / study notes: organizational only.

## `sources/bpf-next/include/linux/sched/task_stack.h`
Purpose: kernel task-stack access and lifetime helpers. It abstracts stack location, end-of-stack detection, optional stack refcounting, and debug helpers.
Key symbols: `task_stack_page()`, `setup_thread_stack()`, `end_of_stack()`, `try_get_task_stack()`, `put_task_stack()`, `task_stack_end_corrupted()`, `object_is_on_stack()`, `stack_not_used()`, `set_task_stack_end_magic()`, `kstack_end()`.
Integration / risks / study notes: semantics differ materially depending on `CONFIG_THREAD_INFO_IN_TASK`; non-current task stack access may require a refcount pin. Stack corruption checks rely on `STACK_END_MAGIC`, so tooling around stack validation should use these helpers rather than layout assumptions.

## `sources/bpf-next/include/linux/sched/thread_info_api.h`
Purpose: include wrapper for thread-info APIs. It simply includes `linux/thread_info.h`.
Key symbols: none locally.
Integration / risks / study notes: no local behavior.

## `sources/bpf-next/include/linux/sched/topology.h`
Purpose: scheduler topology and scheduling-domain construction API. It generates `SD_*` enums from `sd_flags.h`, defines `sched_domain` / topology-level structures, and exposes topology queries and rebuild hooks.
Key symbols: `sched_domain`, `sched_domain_shared`, `sched_domain_topology_level`, `sched_domain_span()`, `partition_sched_domains()`, `alloc/free_sched_domains()`, topology mask callbacks, `rebuild_sched_domains_energy()`, and arch capacity/pressure hooks.
Integration / risks / study notes: `sched_domain_span()` deliberately avoids C flexible-array syntax due to initialization hazards; that comment is important for any layout-sensitive work. This header sits at the center of SMP load balancing, capacity asymmetry, cache sharing, and energy-aware scheduling topology setup.

## `sources/bpf-next/include/linux/sched/types.h`
Purpose: shared simple type definitions for scheduler code. It currently defines `struct task_cputime`.
Key symbols: `struct task_cputime { stime, utime, sum_exec_runtime; }`.
Integration / risks / study notes: despite its simplicity, this type is reused across scheduler, signal, and proc/accounting APIs, so field meanings are stable and widely depended on.

## `sources/bpf-next/include/linux/sched/user.h`
Purpose: per-UID kernel resource accounting structure and helpers. It defines `struct user_struct`, lookup/allocation APIs, and the global root user.
Key symbols: `user_struct` fields for refcounting, epoll watches, unix inflight FDs, pipe buffer pages, locked VM, ratelimit state; `find_user()`, `alloc_uid()`, `get_uid()`, `free_uid()`, `INIT_USER`.
Integration / risks / study notes: the structure is heavily config-shaped, so memory layout varies with enabled subsystems. It is a scheduler-adjacent resource owner object rather than direct scheduling policy state.

## `sources/bpf-next/include/linux/sched/vhost_task.h`
Purpose: API for vhost-managed kernel tasks. It exposes create/start/stop/wake operations around an opaque `struct vhost_task`.
Key symbols: `vhost_task_create()`, `vhost_task_start()`, `vhost_task_stop()`, `vhost_task_wake()`.
Integration / risks / study notes: this header reveals only the lifecycle surface; internal scheduling/worker semantics are intentionally hidden. Callback contracts are the visible integration point.

## `sources/bpf-next/include/linux/sched/wake_q.h`
Purpose: batched deferred wakeup API. It lets code accumulate tasks already logically marked runnable and then issue wakeups after dropping contended locks.
Key symbols: `wake_q_head`, `WAKE_Q_HEAD_INITIALIZER`, `DEFINE_WAKE_Q`, `wake_q_init()`, `wake_q_empty()`, `wake_q_add()`, `wake_q_add_safe()`, `wake_up_q()`, and unlock-and-wake helpers.
Integration / risks / study notes: comments spell out the key invariant: once a task is put on a wake queue, `wake_up_q()` must follow, and tasks must already be ready to wake at `wake_q_add()` time. This can create spurious wakeups, so waiters must loop on conditions.

## `sources/bpf-next/include/linux/sched/xacct.h`
Purpose: tiny extended task accounting helpers for I/O counters. It updates per-task `ioac` fields when `CONFIG_TASK_XACCT` is enabled.
Key symbols: `add_rchar()`, `add_wchar()`, `inc_syscr()`, `inc_syscw()`.
Integration / risks / study notes: disabled builds compile these to no-ops, so callers can instrument unconditionally. The API is intentionally minimal and purely accounting-oriented.

## `sources/bpf-next/include/linux/sched_clock.h`
Purpose: generic sched_clock registration/read-side extension support. It defines the read-side data structure and registration helpers used by generic sched_clock implementations.
Key symbols: `struct clock_read_data`, `sched_clock_read_begin()`, `sched_clock_read_retry()`, `generic_sched_clock_init()`, `sched_clock_register()`.
Integration / risks / study notes: comments emphasize hotpath constraints; the struct is tuned to fit with its seqcount in one cacheline. This is low-level timekeeping glue and is especially relevant to arch/clocksource code, not ordinary scheduler callers.

## `sources/bpf-next/include/linux/scmi_imx_protocol.h`
Purpose: NXP i.MX SCMI vendor-extension protocol definitions. It declares protocol IDs, vendor strings, notification payloads, and operation tables for BBM, misc control, low-power mode management, and CPU control.
Key symbols: `SCMI_PROTOCOL_IMX_*`, `SCMI_IMX_VENDOR/SUBVENDOR`, ops tables like `scmi_imx_bbm_proto_ops`, `scmi_imx_misc_proto_ops`, `scmi_imx_lmm_proto_ops`, `scmi_imx_cpu_proto_ops`, notification structs, and LMM state/info definitions.
Integration / risks / study notes: this is a protocol contract header, so structure layout and constant values are externally significant to SCMI driver implementations. The function-pointer ops pattern implies protocol instances are registered elsewhere; users must match the exact per-protocol payload/state semantics described here.
