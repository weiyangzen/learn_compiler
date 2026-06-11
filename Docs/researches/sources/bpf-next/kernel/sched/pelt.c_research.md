# Research: sources/bpf-next/kernel/sched/pelt.c

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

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
