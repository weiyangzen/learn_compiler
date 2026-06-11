# Research: sources/bpf-next/include/trace/events/damon.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/damon.h`
- Purpose: DAMON/DAMOS tracepoints for scheme statistics, estimated size (`esz`), per-region scheme application, monitor interval tuning, and aggregation output.
- Important symbols/configuration: `damos_before_apply` is conditional and only emits when `do_trace` is true; `damos_stat_after_apply_interval` records detailed counters from `struct damos_stat`.
- Dependencies: `linux/damon.h`, `linux/types.h`, `linux/tracepoint.h`.
- Integration role: exposes DAMON policy evaluation and region activity summaries for memory-monitoring/optimization workflows.
- Risks: `damos_before_apply` converts `nr_accesses_bp` by dividing by `10000`, so the trace exports a derived value, not the raw basis-point field. In `damos_stat_after_apply_interval`, the format string label repeats `sz_tried` where the payload is actually `sz_applied`.
- Study notes: this file mixes raw measurements and presentation-layer derivations; those conversions are important when validating trace output against in-memory structs.
