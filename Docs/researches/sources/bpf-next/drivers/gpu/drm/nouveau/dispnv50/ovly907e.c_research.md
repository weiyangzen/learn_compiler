# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly907e.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly907e.c`
Kepler/Maxwell-style overlay backend using `NV907E`. Differences from 827e are mostly class-specific method enums, composition mode `OPAQUE`, an extra float format (`XBGR16161616F`), and a different interlock-data shift in `ovly907e_new()`. It reuses notifier handling from `ovly827e`; risk is continued reliance on older shared notifier semantics across class generations.
