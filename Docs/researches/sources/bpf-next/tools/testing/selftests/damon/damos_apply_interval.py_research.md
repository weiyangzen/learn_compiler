# Research: sources/bpf-next/tools/testing/selftests/damon/damos_apply_interval.py

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/damos_apply_interval.py`
Purpose: checks that per-scheme `apply_interval_us` influences how often DAMOS schemes are tried. Important symbols: two schemes with identical access patterns but one default interval (`0`) and one explicit `10ms`, then comparison of `scheme.stats.nr_tried`. Dependencies: `_damon_sysfs`, `./access_memory`, DAMON stats update support. Integration role: validates a performance/control-plane aspect of DAMOS scheduling rather than the action outcomes themselves. Risks: no explicit stop of kdamond or child on success path; expected ratio threshold (`>= 9`) is timing-sensitive. Study notes: the test infers scheduling frequency indirectly from stats counters rather than wall-clock event tracing.
