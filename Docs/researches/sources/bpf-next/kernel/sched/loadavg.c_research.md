# Research: sources/bpf-next/kernel/sched/loadavg.c

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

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
