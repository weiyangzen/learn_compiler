# Research: sources/bpf-next/kernel/sched/pelt.h

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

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
