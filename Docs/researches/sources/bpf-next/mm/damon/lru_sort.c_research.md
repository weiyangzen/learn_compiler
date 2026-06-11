# Research: sources/bpf-next/mm/damon/lru_sort.c

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/damon/lru_sort.c`
- Purpose: policy module implementing DAMON-based LRU prioritization/deprioritization of hot/cold memory regions.
- Important symbols/configuration: module params for `enabled`, `commit_inputs`, `active_mem_bp`, `autotune_monitoring_intervals`, `filter_young_pages`, `hot_thres_access_freq`, `cold_min_age`, quota/watermark/monitoring attributes, monitor region bounds, and `addr_unit`; scheme builders `damon_lru_sort_new_hot_scheme()` / `...cold_scheme()`.
- Dependencies: DAMON core APIs, `modules-common.h` parameter macros, physical-address context helper `damon_modules_new_paddr_ctx_target()`, and backend support for actions such as `DAMOS_LRU_PRIO` / `DAMOS_LRU_DEPRIO`.
- Integration role: builds one DAMON context with two schemes, commits parameters into the live context, and uses a repeating `damon_call_control` to both refresh exported stats and apply deferred parameter commits while running.
- Risks: parameter validation is thin outside `damon_set_attrs()` and `addr_unit`; invalid runtime reconfiguration disables behavior. Thresholds are transformed into `nr_accesses` / age units based on current aggregation interval, so tuning changes semantics.
- Study notes: the module is mostly orchestration; actual monitoring and scheme application live in DAMON core/backends. `enabled` is stateful and routed through `damon_lru_sort_turn()` rather than directly toggling a flag.
