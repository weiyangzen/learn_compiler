# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ce.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ce.c`
- Purpose: RM-side CE object allocation helper.
- Important symbols: `r535_ce_alloc()` fills `NVC0B5_ALLOCATION_PARAMETERS` with `version = 1` and engine type `COPY0 + inst`; exported as `r535_ce`.
- Dependencies/integration: used by generic RM engine-object allocation when the target engine type is CE.
- Risks/study notes: very small shim; assumes a stable CE allocation ABI.
