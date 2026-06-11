# Research: sources/bpf-next/net/sched/sch_pie.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_pie.c`
- Purpose: implements the PIE AQM scheduler, adapting drop/mark probability to keep queueing delay near a target.
- Important symbols/config: `struct pie_sched_data`, `pie_drop_early()`, `pie_process_dequeue()`, `pie_calculate_probability()`, `adapt_timer`, `struct pie_params/vars/stats`.
- Core flow: enqueue drops or ECN-marks early based on current probability and backlog; dequeue updates delay/drain-rate estimates; a timer periodically recomputes `vars->prob` from target error and queue-delay trend.
- Dependencies: shared PIE primitives from `net/pie.h`, ECN marking, psched time conversion, timer APIs, qdisc head/tail queue helpers.
- Integration role: qdisc id `"pie"` is a self-contained AQM with stats export through `tc_pie_xstats`.
- Risks: algorithm has two distinct delay-estimation paths depending on `dq_rate_estimator`; burst allowance suppresses early drops temporarily; timer and dequeue both mutate shared controller state, so lock expectations matter.
- Study notes: read `pie_params_init()`/`pie_vars_init()` from `net/pie.h` next; this file mostly wires policy, controller update cadence, and stats.
