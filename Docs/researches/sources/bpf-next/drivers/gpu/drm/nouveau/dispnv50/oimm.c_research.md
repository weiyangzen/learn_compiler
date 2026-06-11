# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/oimm.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/oimm.c`
Dispatch layer for “overlay immediate” channel creation. `nv50_oimm_init()` probes supported overlay-immediate classes with `nvif_mclass()` and selects `oimm507b_init()`. It integrates after overlay plane creation to attach a companion immediate channel; risk is hard-coded legacy class coverage only, so unsupported newer classes fail with a logged error.
