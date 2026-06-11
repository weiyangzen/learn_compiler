## `sources/bpf-next/kernel/sched/features.h`
Purpose: declarative scheduler feature flag table. Each `SCHED_FEAT(name, default)` entry feeds the scheduler’s runtime/static feature infrastructure and controls behavior in fair scheduling, wakeup/preemption, tick handling, load balancing, and utilization estimation.

Important symbols/configuration:
- Placement/EEVDF-related: `PLACE_LAG`, `PLACE_DEADLINE_INITIAL`, `PLACE_REL_DEADLINE`, `RUN_TO_PARITY`, `PREEMPT_SHORT`.
- Buddy/cache locality: `NEXT_BUDDY`, `PICK_BUDDY`, `CACHE_HOT_BUDDY`.
- Queueing/preemption/tick: `DELAY_DEQUEUE`, `DELAY_ZERO`, `WAKEUP_PREEMPTION`, `HRTICK`, `HRTICK_DL`, `TTWU_QUEUE`.
- Capacity/load-balance/utilization: `NONTASK_CAPACITY`, `SIS_UTIL`, `UTIL_EST`, `ATTACH_AGE_LOAD`, `WA_IDLE`, `WA_WEIGHT`, `WA_BIAS`, `NI_RANDOM`, `NI_RATE`.
- Debug/guardrails: `PARANOID_AVG`, `WARN_DOUBLE_CLOCK`, `LATENCY_WARN`.

Dependencies:
- Compile-time config gates materially change defaults: `CONFIG_HRTIMER_REARM_DEFERRED`, `CONFIG_PREEMPT_RT`, `HAVE_RT_PUSH_IPI`.
- Consumed broadly through `sched_feat(...)` checks in scheduler code; `pelt.h` explicitly depends on `UTIL_EST`.

Integration role:
- Central switchboard for scheduler behavior experiments/tuning without scattering defaults across implementation files.
- Encodes performance/latency tradeoffs and some safety/debug toggles.

Risks:
- Feature interactions are subtle; toggles like `RUN_TO_PARITY`, `PREEMPT_SHORT`, `DELAY_DEQUEUE`, and `TTWU_QUEUE` can change latency/fairness/lock-contention behavior globally.
- Defaults differ by build config, so behavioral comparisons across kernels must account for config.

Study notes:
- Read alongside call sites of `sched_feat(...)` to see effective semantics.
- Flags cluster into fair scheduling, RT wakeup mechanics, cache locality, tick control, and diagnostics.

## `sources/bpf-next/kernel/sched/idle.c`
Purpose: generic CPU idle loop plus the idle scheduling class implementation. It bridges architecture hooks, cpuidle, tick/nohz control, suspend-to-idle, and the per-CPU idle task class.

Important symbols/configuration:
- Idle entrypoints: `default_idle_call()`, `cpuidle_idle_call()`, `do_idle()`, `cpu_startup_entry()`.
- Poll mode state: `cpu_idle_force_poll`, `cpu_idle_poll_ctrl()`, boot params `nohlt`/`hlt`.
- Arch hooks: `arch_cpu_idle_prepare/enter/exit/dead()`, weakly defined.
- Precision idle injection: `play_idle_precise()` with `hrtimer`-based exit.
- Idle class ops in `DEFINE_SCHED_CLASS(idle)`.

Dependencies:
- cpuidle framework: `cpuidle_get_device`, `cpuidle_select`, `cpuidle_enter`, `cpuidle_enter_s2idle`, `cpuidle_reflect`.
- Tick/nohz and broadcast handling: `tick_nohz_*`, `tick_broadcast_*`.
- Scheduler core hooks: `schedule_idle`, `scx_update_idle`, `update_rq_avg_idle`, `update_idle_rq_clock_pelt`.
- Optional config paths: `CONFIG_GENERIC_IDLE_POLL_SETUP`, `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST_IDLE`, `CONFIG_SCHED_CLASS_EXT`.

Integration role:
- `do_idle()` is the canonical idle loop for idle threads and coordinates polling state, IRQ discipline, cpuhotplug death, cpuidle selection, and reentry into the scheduler.
- The idle scheduling class is the fallback class for `rq->idle`, never migrates, and mostly exists to integrate idle transitions into normal class callbacks.

Risks:
- IRQ enable/disable sequencing is critical; comments explicitly warn about idle handlers that re-enable interrupts too early.
- `cpu_idle_force_poll` is a global counter, not per-CPU; misuse can pin the system in polling idle.
- `play_idle_precise()` assumes strict task properties (`SCHED_FIFO`, single CPU affinity, kthread, no `mm`).

Study notes:
- Focus on `do_idle()` loop invariants around polling bit, tick restart, and memory ordering before `schedule_idle()`.
- Compare `default_idle_call()` vs `cpuidle_idle_call()` to separate “fallback idle” from governor-driven idle state selection.

## `sources/bpf-next/kernel/sched/isolation.c`
Purpose: housekeeping CPU management for isolated CPU setups (`nohz_full`, `isolcpus`). It maintains cpumasks for work that must stay off isolated CPUs.

Important symbols/configuration:
- Global state: `struct housekeeping housekeeping`, `housekeeping_overridden` static key.
- Query helpers: `housekeeping_enabled()`, `housekeeping_cpumask()`, `housekeeping_any_cpu()`, `housekeeping_affine()`, `housekeeping_test_cpu()`.
- Dynamic update path: `housekeeping_update(struct cpumask *isol_mask)`.
- Boot parsing: `housekeeping_setup()`, `housekeeping_nohz_full_setup()`, `housekeeping_isolcpus_setup()`.
- Types/flags: `HK_FLAG_DOMAIN_BOOT`, `HK_FLAG_DOMAIN`, `HK_FLAG_MANAGED_IRQ`, `HK_FLAG_KERNEL_NOISE`.

Dependencies:
- Uses RCU-protected cpumask pointers and static branches for low overhead in the common case.
- Integrates with PCI probe workqueues, memcg/vmstat workqueues, timer migration, and kthread housekeeping updates.
- Boot-time allocators: `memblock_alloc_or_panic`, `alloc_bootmem_cpumask_var`.

Integration role:
- Provides the scheduler and other subsystems with a canonical “where background kernel work may run” policy.
- Supports runtime domain updates (`housekeeping_update`) after boot for domain isolation.

Risks:
- Setup logic enforces that at least one present/online CPU remains for housekeeping; misconfiguration is rejected or rewritten to include boot CPU.
- Multiple boot arguments must match on overlapping modes (`nohz_full` vs `isolcpus=domain`) or settings are ignored.
- RCU/cpuset/hotplug locking assumptions are encoded in `housekeeping_dereference_check()`.

Study notes:
- Read boot parser behavior carefully: `isolcpus=nohz` maps to kernel-noise isolation, plain `isolcpus=` defaults to domain isolation.
- `housekeeping_any_cpu()` prefers NUMA-nearest CPU, then distributed online selection, then falls back to current CPU.

## `sources/bpf-next/kernel/sched/loadavg.c`
Purpose: global load average computation (`avenrun`) with scalable per-CPU delta folding and NO_HZ compensation.

Important symbols/configuration:
- Global state: `atomic_long_t calc_load_tasks`, `unsigned long calc_load_update`, `unsigned long avenrun[3]`.
- Core helpers: `get_avenrun()`, `calc_load_fold_active()`, `fixed_power_int()`, `calc_load_n()`.
- Main update paths: `calc_global_load()`, `calc_global_load_tick()`.
- NO_HZ support: `calc_load_nohz_start/stop/remote()`, `calc_global_nohz()`.

Dependencies:
- Depends on scheduler runqueue fields `nr_running`, `nr_uninterruptible`, `calc_load_active`, `calc_load_update`.
- Uses tick timing (`jiffies`, `LOAD_FREQ`) and exponential constants/macros from scheduler headers.
- `CONFIG_NO_HZ_COMMON` materially changes the algorithm via dual `calc_load_nohz[]` buckets and `calc_load_idx`.

Integration role:
- Converts distributed per-rq activity deltas into system-wide 1/5/15 minute load averages.
- Handles tickless CPUs by folding active deltas on NO_HZ entry and catching up missed windows in bulk.

Risks:
- Sampling is deliberately approximate; long IRQ-off latency or missed windows “wrecks the sample” but preserves deltas.
- `nr_uninterruptible` is intentionally only globally correct, not per-CPU correct.
- NO_HZ indexing relies on memory barriers around `calc_load_idx`/`calc_load_update`; ordering bugs would double-count or miss windows.

Study notes:
- The important split is: per-CPU active-delta folding vs global exponential smoothing.
- `fixed_power_int()` is the core “skip N windows in O(log N)” helper used both here and PSI.

## `sources/bpf-next/kernel/sched/membarrier.c`
Purpose: implementation of `membarrier(2)` syscall and its expedited registration/execution paths, including sync-core and rseq variants.

Important symbols/configuration:
- Command masks: `MEMBARRIER_CMD_BITMASK`, optional sync-core and rseq bitmask fragments.
- IPI helpers: `ipi_mb()`, `ipi_sync_core()`, `ipi_rseq()`, `ipi_sync_rq_state()`.
- Registration/update paths: `membarrier_exec_mmap()`, `membarrier_update_current_mm()`, `membarrier_register_*()`, `sync_runqueues_membarrier_state()`.
- Execution paths: `membarrier_global_expedited()`, `membarrier_private_expedited()`.
- Syscall entry: `SYSCALL_DEFINE3(membarrier, ...)`.

Dependencies:
- Uses `current->mm`, `mm->membarrier_state`, per-rq `membarrier_state`, RCU iteration over `rq->curr`, and cross-CPU calls (`smp_call_function_*`, `on_each_cpu_mask`).
- Config-dependent features: `CONFIG_ARCH_HAS_MEMBARRIER_SYNC_CORE`, `CONFIG_RSEQ`.
- Serialized by `membarrier_ipi_mutex`.

Integration role:
- Exposes userspace-visible memory ordering guarantees by coordinating scheduler state, mm registration state, and remote CPU barriers.
- Scheduler must keep `rq->membarrier_state` synchronized with `mm->membarrier_state` for fast eligibility checks.

Risks:
- Correctness depends on barrier placement; the large header comment documents exact ordering scenarios.
- Registration readiness is split into “bit set” and “READY” states; callers may get `-EPERM` if not registered.
- CPU-targeted RSEQ expedited command has stricter flag semantics (`MEMBARRIER_CMD_FLAG_CPU` only there).

Study notes:
- The two key concepts are registration propagation to runqueues and expedited execution over CPUs currently running the target mm.
- Pay attention to optimizations that skip the current CPU except for sync-core, and why.

## `sources/bpf-next/kernel/sched/pelt.c`
Purpose: Per-Entity Load Tracking implementation. It decays and accumulates runnable/load/utilization history for tasks, cfs runqueues, RT/DL classes, hardware pressure, and IRQ time.

Important symbols/configuration:
- Decay math: `decay_load()`, `__accumulate_pelt_segments()`, `accumulate_sum()`.
- Time/sample update core: `___update_load_sum()`, `___update_load_avg()`.
- Public updaters: `__update_load_avg_blocked_se()`, `__update_load_avg_se()`, `__update_load_avg_cfs_rq()`, `update_rt_rq_load_avg()`, `update_dl_rq_load_avg()`, `update_hw_load_avg()`, `update_irq_load_avg()`, `update_other_load_avgs()`.

Dependencies:
- Includes `pelt.h`, which provides dividers, rq clock helpers, feature hook `cfs_se_util_change()`, and generated constants via `sched-pelt.h`.
- Uses scheduler clock domains (`rq_clock_pelt`, `rq_clock_task`) and capacity scaling (`arch_scale_*`, `cap_scale`).
- Optional code under `CONFIG_SCHED_HW_PRESSURE` and `CONFIG_HAVE_SCHED_AVG_IRQ`.

Integration role:
- Supplies core scheduler signals used for fairness, utilization estimation, capacity invariance, and frequency selection.
- `update_other_load_avgs()` is the scheduler-side entrypoint for non-CFS subsystems once rq clock is current.

Risks:
- Time normalization is subtle: PELT uses 1024ns units and scales runtime by CPU/frequency capacity.
- Special handling for zero load/runnable/running avoids inconsistent states when entities are dequeued but still referenced as current.
- IRQ accounting is intentionally pessimistic about timing placement.

Study notes:
- Separate “sum” vs “avg”: sums are exponentially decayed accumulators; avgs are normalized by a moving divider.
- The comments describing task/group/cfs_rq semantics are the best map for what each metric means.

## `sources/bpf-next/kernel/sched/pelt.h`
Purpose: PELT interface/header layer exposing update prototypes plus inline helpers for dividers, util-est flag maintenance, and PELT clock management.

Important symbols/configuration:
- API declarations: `__update_load_avg_*`, `update_rt_rq_load_avg()`, `update_dl_rq_load_avg()`, `update_other_load_avgs()`.
- Optional stubs/helpers: `update_hw_load_avg()`, `hw_load_avg()`, `update_irq_load_avg()`.
- Divider helpers: `PELT_MIN_DIVIDER`, `get_pelt_divider()`.
- Util-est integration: `cfs_se_util_change()`.
- Clock helpers: `rq_clock_pelt()`, `_update_idle_rq_clock_pelt()`, `update_rq_clock_pelt()`, `update_idle_rq_clock_pelt()`, and `cfs_rq_clock_pelt()` under `CONFIG_CFS_BANDWIDTH`.

Dependencies:
- Includes `sched.h` and generated `sched-pelt.h`.
- Depends on scheduler feature flag `sched_feat(UTIL_EST)`.
- Uses capacity scaling and rq/cfs_rq fields like `clock_pelt`, `lost_idle_time`, `throttled_clock_pelt_time`.

Integration role:
- Defines the invariants around PELT timekeeping, especially how rq clocks scale during execution and resync during idle/throttling.
- Provides no-op stubs when optional subsystems are disabled, simplifying call sites.

Risks:
- Idle-time/lost-idle accounting is easy to misread; `lost_idle_time` compensates when a fully utilized rq would otherwise “steal” idle.
- Memory ordering matters in `_update_idle_rq_clock_pelt()` due to paired reads in migration code.
- `cfs_se_util_change()` only clears `UTIL_AVG_UNCHANGED`; callers expecting more must not over-assume.

Study notes:
- This file is the bridge between abstract PELT math and scheduler clocks.
- Read together with `pelt.c` to connect raw accumulation with rq/cfs_rq time normalization.

## `sources/bpf-next/kernel/sched/psi.c`
Purpose: Pressure Stall Information tracking for CPU, memory, I/O, and optional IRQ pressure, including running averages, procfs reporting, and threshold-trigger polling.

Important symbols/configuration:
- Global gates: `psi_disabled`, `psi_cgroups_enabled`, boot param `psi=`.
- Core state: per-CPU `psi_group_cpu`, `psi_system`, per-CPU seqcounts `psi_seq`.
- Sampling/aggregation: `group_init()`, `get_recent_times()`, `collect_percpu_times()`, `calc_avgs()`, `update_averages()`, `psi_avgs_work()`.
- Task/rq hooks: `psi_task_change()`, `psi_task_switch()`, `psi_account_irqtime()`, `psi_memstall_enter/leave()`.
- Trigger machinery: `psi_trigger_create/destroy/poll()`, `psi_rtpoll_worker()`, `update_triggers()`, sliding window helpers.
- Userspace exposure: `psi_show()`, proc handlers under `/proc/pressure/*`.

Dependencies:
- Scheduler state transitions and rq locking are central; `psi_group_change()` asserts rq lock and updates per-cpu task counters/state masks.
- Uses delayed work for averages and a dedicated kthread/timer path for privileged realtime polling triggers.
- Optional cgroup integration under `CONFIG_CGROUPS`; IRQ path under `CONFIG_IRQ_TIME_ACCOUNTING`.

Integration role:
- Converts task state transitions into wall-clock pressure metrics and triggerable threshold events.
- Hooks into enqueue/dequeue/switch/memstall/cgroup migration paths to keep system and cgroup PSI accurate.

Risks:
- State accounting is intentionally lockless for readers and uses seqcounts; any writer-side inconsistency can surface as underflow/inconsistent-state diagnostics (`psi_bug`).
- Trigger lifecycle is subtle due to RCU, delayed work, per-group kthread creation, and cgroup teardown.
- Aggregation may defer over-period samples instead of clipping silently; this changes when spikes appear in averages.

Study notes:
- The conceptual core is `test_states()` plus `psi_group_change()`: task counters become PSI state bits, then time buckets.
- Distinguish `PSI_AVGS` periodic aggregation from privileged `PSI_POLL` realtime trigger tracking.

## `sources/bpf-next/kernel/sched/rq-offsets.c`
Purpose: tiny build-time offset generator for scheduler ABI/tooling consumers.

Important symbols/configuration:
- `#define COMPILE_OFFSETS` enables `DEFINE(...)` emission patterns from kbuild headers.
- Emits `RQ_nr_pinned = offsetof(struct rq, nr_pinned)` from `main()`.

Dependencies:
- Includes `<linux/kbuild.h>`, `<linux/types.h>`, and local `sched.h`.
- Depends on kbuild’s offset-generation convention rather than runtime behavior.

Integration role:
- Supplies generated constant offsets for external assembly/BPF/tooling code that needs stable access to selected `struct rq` fields at build time.

Risks:
- Extremely sensitive to `struct rq` layout changes; generated consumers must be rebuilt with the matching kernel source.
- Only the visible offset is exported here; broader ABI expectations live elsewhere.

Study notes:
- This file is not scheduler logic; it is scheduler-structure metadata generation.

## `sources/bpf-next/kernel/sched/rt.c`
Purpose: Real-time scheduler class implementation for `SCHED_FIFO` and `SCHED_RR`, including priority queues, SMP push/pull balancing, runtime bandwidth throttling, and RT group scheduling.

Important symbols/configuration:
- Tunables: `sched_rr_timeslice`, `sysctl_sched_rt_period`, `sysctl_sched_rt_runtime`, plus sysctl handlers.
- Core structures/init: `init_rt_rq()`, `init_rt_bandwidth()`, `alloc_rt_sched_group()`, `init_tg_rt_entry()`.
- Enqueue/dequeue/pick: `enqueue_task_rt()`, `dequeue_task_rt()`, `pick_task_rt()`, `set_next_task_rt()`, `put_prev_task_rt()`.
- Runtime accounting/throttling: `update_curr_rt()`, `sched_rt_runtime_exceeded()`, `do_sched_rt_period_timer()`, `balance_runtime()`.
- SMP balancing: `find_lowest_rq()`, `push_rt_task()`, `pull_rt_task()`, overload tracking, optional `RT_PUSH_IPI` path.
- Class registration: `DEFINE_SCHED_CLASS(rt)`.

Dependencies:
- Includes `pelt.h` for RT PELT updates.
- Relies heavily on runqueue/root-domain state (`cpupri`, overload masks/counts, callbacks, stop work, cpufreq util updates).
- Large compile-time splits: `CONFIG_RT_GROUP_SCHED`, `CONFIG_SYSCTL`, `CONFIG_UCLAMP_TASK`, `HAVE_RT_PUSH_IPI`, `CONFIG_SCHED_CORE`, `CONFIG_POSIX_TIMERS`.

Integration role:
- Implements fixed-priority scheduling with per-priority FIFO queues, round-robin slices for `SCHED_RR`, and cross-CPU migration to keep highest-priority RT work running.
- Coordinates bandwidth throttling both globally and per task-group, with admission-style validation for cgroup RT quotas.

Risks:
- Concurrency is intricate: many paths may drop/reacquire rq locks, double-lock runqueues, or schedule stopper work.
- Push/pull behavior interacts with migration-disabled tasks, CPU affinity, heterogenous capacity (`uclamp`), and root-domain overload state.
- Throttling correctness depends on timer/runtime accounting; misconfiguration can starve RT work or leave CPUs indefinitely throttled.

Study notes:
- Useful mental split: local queue management, global SMP balancing, and bandwidth control are three mostly separate subsystems in one file.
- The overload path (`rt_set_overload`, `push_rt_task`, `pull_rt_task`, optional `RT_PUSH_IPI`) is the core SMP scaling logic.

## `sources/bpf-next/kernel/sched/sched-pelt.h`
Purpose: generated constant table/header for PELT decay math.

Important symbols/configuration:
- `runnable_avg_yN_inv[]`: 32-entry lookup table of fixed-point inverse decay coefficients.
- `LOAD_AVG_PERIOD 32`
- `LOAD_AVG_MAX 47742`

Dependencies:
- Included by `pelt.h`; consumed by `pelt.c`’s `decay_load()`.

Integration role:
- Encodes the precomputed constants needed for constant-time decay without runtime exponentiation.
- Marked generated and not to be edited manually.

Risks:
- Any mismatch between generator assumptions and consumers would corrupt scheduler load tracking.
- Because it is generated, manual edits would likely be overwritten or become inconsistent with documentation/tooling.

Study notes:
- This file is pure data/config for PELT math; all behavioral meaning comes from `pelt.c`/`pelt.h`.
