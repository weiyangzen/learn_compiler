# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/ior.c

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/ior.c`
Purpose: generic IOR (DAC/SOR/PIOR) object lookup/allocation/deletion and naming. Important symbols: `nvkm_ior_find()`, `nvkm_ior_new_()`, `nvkm_ior_del()`, `nvkm_ior_name[]`. Dependencies/integration: per-generation backends provide `nvkm_ior_func` implementations; common display teardown walks this list. Risks/study notes: small but foundational; understanding IOR creation helps interpret how outputs later bind to physical encoder resources.
