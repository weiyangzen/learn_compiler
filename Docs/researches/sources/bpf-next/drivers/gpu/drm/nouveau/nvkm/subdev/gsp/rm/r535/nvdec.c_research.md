# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvdec.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvdec.c`
- Purpose: r535 NVDEC engine allocator wrapper.
- Important symbols: `r535_nvdec_alloc`, `r535_nvdec`.
- Dependencies: `nvkm_gsp_rm_alloc_get/wr` and ABI struct `NV_BSP_ALLOCATION_PARAMETERS` from `nvrm/nvdec.h`.
- Integration role: fills the `rm->api->nvdec->alloc` hook so FIFO/channel code can instantiate RM NVDEC objects with the selected engine instance.
- Risks: assumes the ABI struct layout and `engineInstance` semantics match RM; no extra validation beyond allocator failure.
- Study notes: pattern matches `nvenc.c`, `nvjpg.c`, `ofa.c`; only the parameter struct type differs.
