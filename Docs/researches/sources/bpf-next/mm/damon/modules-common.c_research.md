# Research: sources/bpf-next/mm/damon/modules-common.c

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/damon/modules-common.c`
- Purpose: small helper for DAMON policy modules that need a standard physical-address monitoring context and target.
- Important symbols: `damon_modules_new_paddr_ctx_target()`.
- Dependencies: DAMON core constructors and `damon_select_ops(ctx, DAMON_OPS_PADDR)`.
- Integration role: removes repeated boilerplate from modules like `lru_sort.c`.
- Risks: fails with `-EINVAL` if the PADDR ops were not registered, so modules depend on backend availability, not just `CONFIG_DAMON`.
