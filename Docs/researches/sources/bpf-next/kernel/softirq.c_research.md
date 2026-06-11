# Research: sources/bpf-next/kernel/softirq.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/softirq.c`
- Purpose: core softirq/tasklet execution engine, including bottom-half disable/enable semantics, interrupt entry/exit hooks, per-CPU `ksoftirqd`, and optional forced-threaded timer handling.
- Important symbols: `softirq_vec[]`, `ksoftirqd`, `softirq_to_name[]`, `__local_bh_disable_ip()` / `__local_bh_enable_ip()`, `handle_softirqs()`, `__do_softirq()`, `raise_softirq*()`, tasklet queues/actions, `softirq_threads`, optional `timer_thread`.
- Dependencies/config: major split on `CONFIG_PREEMPT_RT`; also depends on IRQ tracing, SMP boot threads, hotplug, tasklets, workqueues, timer/RCU/tick code, and optional `CONFIG_IRQ_FORCED_THREADING`.
- Integration role: bridges hardirq exit into deferred work execution, either inline or via `ksoftirqd`; provides legacy tasklet scheduling on top of softirq vectors; hooks CPU hotplug via `takeover_tasklets()`.
- Risks: PREEMPT_RT path changes locking and wakeup rules substantially; preempt count mismatches are detected but indicate severe callback bugs; tasklets can requeue themselves and are explicitly discouraged for new code; starvation/fairness is bounded by `MAX_SOFTIRQ_TIME` and `MAX_SOFTIRQ_RESTART`.
- Study notes: compare RT vs non-RT `invoke_softirq()` and BH accounting; the `smpboot_register_percpu_thread(&softirq_threads)` path ties this file directly to `smpboot.c`.
