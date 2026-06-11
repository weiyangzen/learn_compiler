# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-limits.h

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-limits.h`
- Generated logical-ID header for the limit table. It gives every capability a stable integer ID plus per-array offset macros and the `struct ccs_limit` definition.
- Important symbols: `CCS_L_*` IDs, `*_OFFSET(n)` helpers for multi-entry limits, `CCS_L_LAST` as the table bound, and `CCS_L_FL_SAME_REG` as the cache-layout merge flag.
- Dependencies: used by `ccs-core.c`, `ccs-reg-access.c`, and `ccs-quirk.c`; paired one-to-one with `ccs-limits.c`.
- Integration role: these numeric IDs are the index space for `ccs_replace_limit()`, `ccs_get_limit()`, and the `CCS_LIM`/`CCS_LIM_AT` convenience macros in `ccs.h`.
- The file is effectively part of the driver’s internal ABI: other code assumes these exact values and offset formulas when indexing `sensor->ccs_limits`.
- Risks/study notes: because many offsets are element-count based rather than byte-count based at call sites, callers must route through `CCS_LIM_AT(...)` instead of inventing offsets manually.
