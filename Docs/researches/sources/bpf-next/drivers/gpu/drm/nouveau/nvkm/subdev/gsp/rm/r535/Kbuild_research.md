# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/Kbuild

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/Kbuild`
- Purpose: build manifest for the R535 RM implementation layer.
- Important symbols/configuration: compiles RM transport/core (`rm`, `gsp`, `rpc`, `ctrl`, `alloc`, `client`, `device`) plus BAR/FBSR/VMM, display, FIFO, and per-engine modules.
- Dependencies/integration: defines the concrete RM API implementation used by many GSP backends in this subset.
- Risks/study notes: file ordering hints at the layering: transport first, then subsystems.
