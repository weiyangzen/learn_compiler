# Research: sources/bpf-next/kernel/sched/features.h

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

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
