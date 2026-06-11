# Research: sources/bpf-next/tools/testing/selftests/damon/lru_sort.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/lru_sort.sh`
Purpose: simple module-parameter test for `damon_lru_sort` enable/disable behavior and corresponding `kdamond` process lifecycle. Important symbols: `damon_lru_sort_enabled`, `pgrep kdamond`, and writing `Y`/`N` to the parameter file. Dependencies: root, `/sys/module/damon_lru_sort/parameters/enabled`, and no other running kdamond instances. Integration role: validates that toggling the module parameter starts exactly one worker and then stops it. Risks: assumes global system quiescence with respect to other DAMON users; `pgrep`-count assertions are coarse. Study notes: this is a module-parameter smoke test, not a functional test of sorting policy.
