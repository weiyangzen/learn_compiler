# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly917e.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly917e.c`
Thin variant over `ovly907e` for a newer class. Only the format table changes, adding `XRGB2101010`, while constructor logic still delegates to `ovly507e_new_()` with `ovly907e` ops. Integration role is mostly capability declaration; risk is that class-specific behavioral differences are assumed nonexistent.
