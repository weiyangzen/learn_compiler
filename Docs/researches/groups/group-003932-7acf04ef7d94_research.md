## `sources/bpf-next/kernel/sched/core_sched.c`
- Purpose: manages per-task core-scheduling cookies so SMT siblings can be co-scheduled only with compatible tasks; also exposes the `PR_SCHED_CORE` control path.
- Important symbols: `sched_core_alloc_cookie()`, `sched_core_get/put_cookie()`, `sched_core_update_cookie()`, `sched_core_share_pid()`, and under `CONFIG_SCHEDSTATS` the force-idle accounting helpers `__sched_core_account_forceidle()` / `__sched_core_tick()`.
- Dependencies/integration: relies on `sched.h` runqueue helpers (`task_rq_lock()`, `sched_core_enqueue/dequeue()`, `resched_curr()`), task lifetime APIs (`get_task_struct()`), pid iteration, `ptrace_may_access()`, and `put_user()` for the prctl ABI.
- Risks/study notes: cookie lifetime is manual and refcounted by pointer value; correctness depends on lock ordering (`pi_lock`, rq lock, tasklist lock), core-sched enablement invariants, and race-safe enqueue/dequeue around live cookie changes. `PR_SCHED_CORE_GET` hashes the cookie before returning it, so user-visible IDs are not raw pointers.

## `sources/bpf-next/kernel/sched/cpuacct.c`
- Purpose: legacy cgroup CPU accounting controller that accumulates per-cgroup CPU usage and exports it through cgroup files like `usage`, `usage_user`, `usage_sys`, `usage_percpu*`, `usage_all`, and `stat`.
- Important symbols: `struct cpuacct`, `cpuacct_css_alloc/free()`, `cpuacct_cpuusage_read/write()`, `cpuacct_charge()`, `cpuacct_account_field()`, and the `files[]` `cftype` table registered via `cpuacct_cgrp_subsys`.
- Dependencies/integration: built on cgroup CSS APIs, per-CPU storage, `kernel_cpustat`, and scheduler-side hooks that call `cpuacct_charge()` and `cpuacct_account_field()` when task execution time is charged.
- Risks/study notes: 32-bit safety depends on taking `rq->lock` around 64-bit reads/writes; resets are intentionally disallowed for the root cpuacct; accounting propagates up the cpuacct parent chain, so hierarchy cost is proportional to ancestry depth.

## `sources/bpf-next/kernel/sched/cpudeadline.c`
- Purpose: maintains a global max-heap of CPUs keyed by their earliest runnable deadline, allowing deadline scheduling to find CPUs whose current deadline state can accept a migrating task.
- Important symbols: heap primitives `cpudl_heapify_up/down()`, selection path `cpudl_find()`, mutators `cpudl_set()` / `cpudl_clear()`, and lifecycle `cpudl_init()` / `cpudl_cleanup()`.
- Dependencies/integration: used by the SCHED_DEADLINE class through `rq->rd->cpudl`; depends on cpumasks, `dl_time_before()`, CPU capacity helpers, and per-CPU rq state.
- Risks/study notes: `elements[]` serves both as heap slots and a CPU-to-index map via `elements[cpu].idx`, which is compact but easy to misread. Concurrency is protected by `cp->lock`; free-CPU handling is intertwined with heap presence and the `online` flag passed to `cpudl_clear()`.

## `sources/bpf-next/kernel/sched/cpudeadline.h`
- Purpose: public scheduler-internal definition of the CPU-deadline heap data structure and API.
- Important symbols: `IDX_INVALID`, `struct cpudl_item { dl, cpu, idx; }`, `struct cpudl { lock, size, free_cpus, elements; }`, and the exported find/set/clear/init/cleanup prototypes.
- Dependencies/integration: consumed by deadline scheduling and root-domain code; requires `spinlock.h`, `types.h`, and `cpumask_var_t`.
- Risks/study notes: the API assumes callers already obey rq-locking rules documented in the `.c` file; `elements` ownership/lifetime is manual and must be paired with `cpudl_init()` / `cpudl_cleanup()`.

## `sources/bpf-next/kernel/sched/cpufreq.c`
- Purpose: minimal scheduler-side glue for cpufreq update-util hooks.
- Important symbols: per-CPU RCU pointer `cpufreq_update_util_data`, `cpufreq_add_update_util_hook()`, `cpufreq_remove_update_util_hook()`, and `cpufreq_this_cpu_can_update()`.
- Dependencies/integration: governors such as schedutil publish callbacks here, and scheduler hot paths call those callbacks from RCU-sched read-side sections; `cpufreq_this_cpu_can_update()` consults policy topology and whether a local hook still exists.
- Risks/study notes: removal only nulls the RCU pointer; callers must synchronize via RCU before freeing backing memory. Hook installation assumes the per-CPU slot is empty and warns otherwise.

## `sources/bpf-next/kernel/sched/cpufreq_schedutil.c`
- Purpose: implements the `schedutil` cpufreq governor that turns scheduler utilization into frequency or performance-level updates, with fast-switch and deferred-work paths.
- Important symbols: `struct sugov_policy`, `struct sugov_cpu`, frequency decision flow `sugov_should_update_freq()` / `get_next_freq()` / `sugov_update_next_freq()`, IO-wait boost logic, shared-policy path `sugov_update_shared()`, and governor lifecycle `sugov_init/start/stop/limits/exit()`.
- Dependencies/integration: depends on cpufreq core/governor APIs, scheduler utilization sources (`effective_cpu_util()`, `cpu_bw_dl()`, `scx_cpuperf_target()`), irq_work/kthread worker infrastructure, sysfs governor attributes, and optional `adjust_perf` driver support.
- Risks/study notes: behavior is heavily config- and platform-dependent (`CONFIG_NO_HZ_COMMON`, fast switch, frequency invariance, shared policies). Correctness hinges on rate limiting, memory barriers around `limits_changed`, and avoiding stale deferred work during CPU/policy teardown.

## `sources/bpf-next/kernel/sched/cpupri.c`
- Purpose: tracks CPU priority classes for RT scheduling so migration decisions can find CPUs running lower-priority RT work with near-constant-time bitmap lookups.
- Important symbols: `convert_prio()`, internal probe `__cpupri_find()`, public search `cpupri_find()` / `cpupri_find_fitness()`, and mutator/lifecycle functions `cpupri_set()`, `cpupri_init()`, `cpupri_cleanup()`.
- Dependencies/integration: used by scheduler root domains and RT/DL balancing; relies on per-priority cpumasks plus atomic counts and memory barriers to publish mask/count changes safely enough for racy readers.
- Risks/study notes: the mapping in `convert_prio()` is inverted relative to Linux prio numbers, so `cpupri` values are conceptual scheduler classes, not raw `p->prio`. Search is intentionally racy and best-effort; comments explain why stale mask/count views are tolerated.

## `sources/bpf-next/kernel/sched/cpupri.h`
- Purpose: defines the RT CPU-priority index structures and public API.
- Important symbols: `CPUPRI_*` constants, `struct cpupri_vec { count, mask; }`, `struct cpupri { pri_to_cpu[], cpu_to_pri; }`, and the exported find/set/init/cleanup prototypes.
- Dependencies/integration: shared by RT and deadline balancing code via root-domain state.
- Risks/study notes: `cpu_to_pri` is dynamically allocated and uses `CPUPRI_INVALID` initialization; consumers need to respect the publish rules implemented in `cpupri_set()` rather than manipulating masks directly.

## `sources/bpf-next/kernel/sched/cputime.c`
- Purpose: central CPU time accounting layer for user/system/guest/idle/IRQ/steal time, with both tick-based and virtual-time-based backends and cgroup propagation.
- Important symbols: accounting entry points `account_user_time()`, `account_system_time()`, `account_idle_time()`, `account_process_tick()`, `thread_group_cputime()`, `cputime_adjust()`, plus config-specific subsystems for IRQ-time accounting and generic/native virtual CPU accounting.
- Dependencies/integration: feeds `kernel_cpustat`, task fields (`utime/stime/gtime`), cgroup hooks (`cgroup_account_cputime_field()`), taskstats/acct, runqueue clocks, paravirt steal accounting, and core-sched force-idle accounting.
- Risks/study notes: much of the complexity is config-driven (`CONFIG_IRQ_TIME_ACCOUNTING`, `CONFIG_VIRT_CPU_ACCOUNTING_*`, `CONFIG_PARAVIRT`, `CONFIG_SCHED_CORE`). Important concurrency patterns are seqcount-protected `vtime`, lock-protected `prev_cputime`, and deliberate acceptance of slightly racy per-CPU IRQ snapshots.

## `sources/bpf-next/kernel/sched/deadline.c`
- Purpose: the main `SCHED_DEADLINE` class implementing EDF plus CBS/GRUB accounting, bandwidth admission control, per-rq deadline trees, migration/push-pull balancing, and deferred deadline servers for fair/ext work.
- Important symbols: bandwidth/accounting helpers (`init_dl_bw()`, `sched_dl_overflow()`, `dl_scaled_delta_exec()`), enqueue/dequeue/update paths (`enqueue_dl_entity()`, `replenish_dl_entity()`, `update_curr_dl_se()`), timers (`dl_task_timer()`, `inactive_task_timer()`, `start_dl_timer()`), migration helpers (`find_later_rq()`, `push_dl_task()`, `pull_dl_task()`), server APIs (`dl_server_*`), and the `DEFINE_SCHED_CLASS(dl)` table.
- Dependencies/integration: deeply tied to root domains, `cpudl` and `cpupri`, cpusets, cpufreq (`cpufreq_update_util()`), hrtimers, schedstats, RT-group bandwidth sharing, and optional features like `CONFIG_SCHED_CORE`, `CONFIG_RT_MUTEXES`, `CONFIG_SCHED_CLASS_EXT`.
- Risks/study notes: this file is dominated by subtle state machines and race handling. Key areas to study carefully are `dl_non_contending` plus inactive timers, deferred-server states, root-domain bandwidth bookkeeping during migration/hotplug, and the distinction between wall-clock deadlines and execution-time accounting.

## `sources/bpf-next/kernel/sched/debug.c`
- Purpose: scheduler debugfs/procfs support for inspecting and tweaking scheduler features, tunables, domains, runqueues, task stats, and deadline server runtime/period parameters.
- Important symbols: debugfs file ops for `features`, `tunable_scaling`, `preempt`, `verbose`, `debug`; server controls via `sched_server_write_common()` and the fair/ext server runtime/period files; printing helpers like `print_cpu()`, `print_cfs_rq()`, `print_rt_rq()`, `print_dl_rq()`, `proc_sched_show_task()`.
- Dependencies/integration: depends on debugfs, seq_file, scheduler global tunables, sched-domain rebuild/debug hooks, NUMA/cgroup/schedstat conditionals, and directly invokes `dl_server_stop()`, `dl_server_apply_params()`, and `dl_server_start()` when editing server parameters.
- Risks/study notes: this is debug/control-plane code, not hot-path scheduling logic, but it mutates live scheduler state under rq locks and domain locks. Output content is highly config-gated, and some files are intentionally marked unsafe or verbose because they expose live internal scheduler state.
