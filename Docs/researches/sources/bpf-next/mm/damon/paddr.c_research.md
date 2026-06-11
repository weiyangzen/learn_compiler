# Research: sources/bpf-next/mm/damon/paddr.c

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/damon/paddr.c`
- Purpose: registers the `DAMON_OPS_PADDR` backend and implements physical-address monitoring plus DAMOS actions over folios/pages.
- Important symbols/config: `damon_pa_phys_addr()` / `damon_pa_core_addr()` convert between DAMON core units and physical bytes using `ctx->addr_unit`; `damon_pa_prepare_access_checks()` and `damon_pa_check_accesses()` drive sampling; `damon_pa_apply_scheme()` supports `PAGEOUT`, LRU priority/depriority, migrate, and `STAT`.
- Dependencies: folio/page primitives, reclaim/migration helpers, DAMON internals from `../internal.h` and `ops-common.h`, and DAMOS filter helpers.
- Integration role: this is the physical-memory execution backend used by higher-level modules such as reclaim/stat/sysfs when they choose `DAMON_OPS_PADDR`.
- Risks: access-check caching uses static state shared across calls; `scheme->last_applied` stores a raw folio pointer after `folio_put()`, so it is a heuristic dedupe marker rather than a lifetime-safe reference; pageout injects a temporary young filter, so behavior depends on filter ordering/default-reject rules.
- Study notes: follow `damon_pa_pageout()`, `damon_pa_de_activate()`, and `damon_pa_migrate()` together; they share the same folio scan/filter pattern and differ mainly in the terminal action.
