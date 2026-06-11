# Research: sources/bpf-next/mm/damon/ops-common.h

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/damon/ops-common.h`
- Purpose: declarations for shared DAMON ops helpers implemented in `ops-common.c`.
- Important symbols: folio acquisition/aging helpers, hot/cold scoring functions, ops-filter matcher, migration helper, and `damos_ops_has_filter()`.
- Dependencies: public DAMON types from `<linux/damon.h>`.
- Integration role: narrow interface used by backend implementations and modules needing shared DAMON MM helpers.
- Study notes: this header is intentionally small; most semantics live in the implementation and the public DAMON type definitions outside the prompt.
