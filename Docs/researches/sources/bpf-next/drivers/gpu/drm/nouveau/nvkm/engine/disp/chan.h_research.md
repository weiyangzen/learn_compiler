# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/chan.h

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/chan.h`
Purpose: shared display-channel type definitions and generation-specific method table declarations. Important symbols: `struct nvkm_disp_chan`, `struct nvkm_disp_chan_func`, `struct nvkm_disp_chan_user`, `struct nvkm_disp_chan_mthd`, plus many exported per-generation channel funcs/method tables. Dependencies/integration: included by common channel code and all generation backends; `mthd` tables are effectively ABI/debug descriptions of MMIO method spaces. Risks/study notes: this header is the best map of channel variants across generations; `ctrl` vs `user` IDs are architecture-sensitive and later code relies on them exactly.
