# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_pd.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_pd.c`
- Purpose: protection domain allocation/teardown and PD table lifecycle.
- Important symbols: `mthca_pd_alloc()` sets `pd->pd_num`, `privileged`, and optional no-translation MR (`pd->ntmr`); `mthca_pd_free()` reverses that; `mthca_init_pd_table()` sizes allocator to `num_pds`.
- Dependencies: generic allocator and MR code (`mthca_mr_alloc_notrans`, `mthca_free_mr`).
- Integration role: called from provider PD verbs; privileged PDs appear to be kernel/internal PDs needing direct access to local memory.
- Risks: privileged allocation is two-stage; if no-translation MR setup fails, PD number is explicitly freed, so callers depend on that cleanup path.
- Study notes: PD numbering limit uses `(1 << 24) - 1`, matching hardware field width rather than `num_pds - 1`.
