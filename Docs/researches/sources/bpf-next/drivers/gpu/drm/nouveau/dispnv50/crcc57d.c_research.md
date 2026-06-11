# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcc57d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcc57d.c`
- Purpose: `c57d` CRC source programming variant while reusing `c37d` notifier layout and context parsing.
- Key details: `crcc57d_set_src()` supports only SOR and SF primary sources in visible code; the exported `crcc57d` table reuses `crcc37d_set_ctx`, `crcc37d_get_entry`, and `crcc37d_ctx_finished`. Study note: PIOR/DAC/RG are absent here, reflecting narrower hardware routing in this backend.
