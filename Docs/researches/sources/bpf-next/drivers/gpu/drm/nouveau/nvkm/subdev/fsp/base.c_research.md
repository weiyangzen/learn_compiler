# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/base.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/base.c`
- Purpose: generic FSP subdevice wrapper and constructor.
- Important symbols: `nvkm_fsp_boot_gsp_fmc()` and `nvkm_fsp_verify_gsp_fmc()` forward through `fsp->func->cot`; `nvkm_fsp_preinit()` waits for secure boot readiness; `nvkm_fsp_new_()` allocates the subdev and initializes an FSP falcon at `0x8f2000`.
- Dependencies/integration: depends on `nvkm_fsp_func` ops from chipset files and Falcon helpers; forms the common base for GH100/GB100/GB202 FSP variants.
- Risks/study notes: public wrappers assume function pointers are present; validation only checks hash/key/signature lengths, not contents.
