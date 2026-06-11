# Research: sources/bpf-next/kernel/sched/idle.c

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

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
