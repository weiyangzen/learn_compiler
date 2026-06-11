# Research: sources/bpf-next/tools/testing/selftests/damon/reclaim.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/reclaim.sh`
Purpose: module-parameter smoke test for `damon_reclaim` enable/disable behavior. Important symbols: `damon_reclaim_enabled`, `pgrep kdamond`, and the same `Y`/`N` toggling pattern as `lru_sort.sh`. Dependencies: root, `/sys/module/damon_reclaim/parameters/enabled`, and no concurrent kdamond activity. Integration role: confirms the reclaim module’s control plane can start and stop a worker. Risks: same quiescence assumption and coarse counting as the lru_sort test. Study notes: the structure is intentionally parallel to `lru_sort.sh`, suggesting these are companion parameter checks.
