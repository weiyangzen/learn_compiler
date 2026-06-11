# Research: sources/bpf-next/mm/damon/reclaim.c

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/damon/reclaim.c`
- Purpose: module-style DAMON-based page reclamation policy with tunable quotas, watermarks, filters, and module parameters.
- Important symbols/config: `enabled`, `commit_inputs`, `min_age`, `addr_unit`, `skip_anon`, `quota_mem_pressure_us`, `quota_autotune_feedback`; `damon_reclaim_new_scheme()` builds a cold-region `DAMOS_PAGEOUT` scheme; `damon_reclaim_turn()` starts/stops the worker.
- Dependencies: DAMON core/module helpers from `modules-common.h`, paddr context/target creation, quota goals, and module parameter infrastructure.
- Integration role: wraps one DAMON context/target pair and exposes a boot/runtime control surface via module params instead of sysfs.
- Risks: `commit_inputs` replays nearly all parameters into a fresh context and disables reclaim on invalid input; `addr_unit` must stay nonzero; `min_age` is converted by dividing with `aggr_interval`, so zero aggregation interval is explicitly rejected.
- Study notes: the main path is `damon_reclaim_apply_parameters()`; it shows exactly which parameters become context attrs, which become scheme knobs, and where defaults like “biggest System RAM” are chosen.
