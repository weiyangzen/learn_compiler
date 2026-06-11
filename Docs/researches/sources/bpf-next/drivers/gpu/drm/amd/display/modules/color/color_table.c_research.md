# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_table.c

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_table.c`
Purpose: storage and init-state tracking for precomputed PQ and de-PQ tables.

Important symbols/configuration: static `pq_table`, `de_pq_table`, and booleans `pq_initialized`, `de_pg_initialized`; trivial getters/setters around `enum table_type`.

Dependencies/integration: used by `color_gamma.c` for lazy precomputation caching.

Risks: no locking around global mutable state; `de_pg_initialized` name looks like a typo for `de_pq_initialized` but is internally consistent.

Study notes: this file is intentionally tiny; the actual table population lives in `color_gamma.c`.
