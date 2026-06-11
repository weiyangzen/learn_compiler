# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/client.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/client.c`
- Purpose: R535-specific RM root client allocation.
- Important symbols: `r535_gsp_client_ctor()` allocates `NV01_ROOT` using `NV0000_ALLOC_PARAMETERS`, sets `hClient` and `processID = ~0`; exported via `r535_client`.
- Dependencies/integration: plugged into generic `nvkm_gsp_client_ctor()`.
- Risks/study notes: `processID = ~0` is an intentional sentinel but undocumented here.
