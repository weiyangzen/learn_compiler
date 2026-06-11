# Research: sources/bpf-next/mm/damon/ops-common.c

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/damon/ops-common.c`
- Purpose: common backend helpers for DAMON operations, especially folio aging/youngness checks, scoring, ops-level filters, and folio migration.
- Important symbols: `damon_get_folio()`, `damon_ptep_mkold()`, `damon_pmdp_mkold()`, `damon_folio_mkold()`, `damon_folio_young()`, scoring helpers `damon_hot_score()` / `damon_cold_score()`, ops filter matcher `damos_folio_filter_match()`, NUMA migration helper `damon_migrate_pages()`.
- Dependencies: page table walking, rmap walks, MMU notifier aging, page-idle bits, folio/LRU APIs, migration APIs, memcg and NUMA infrastructure.
- Integration role: backend-neutral primitives reused by DAMON address-space implementations and policy actions. It converts DAMOS filters like `YOUNG`, `MEMCG`, `HUGEPAGE_SIZE`, `UNMAPPED` into concrete folio checks.
- Risks: many checks are opportunistic (`folio_trylock`, lockless presence/young tests), so failures may degrade monitoring fidelity rather than hard-fail. Migration ignores cpuset/mempolicy and uses aggressive NOWAIT-style allocation on target nodes.
- Study notes: `damon_folio_young()` and `damon_folio_mkold()` are central for access sampling; scoring mixes access frequency and age into a normalized `DAMOS_MAX_SCORE` space used by quota heuristics.
