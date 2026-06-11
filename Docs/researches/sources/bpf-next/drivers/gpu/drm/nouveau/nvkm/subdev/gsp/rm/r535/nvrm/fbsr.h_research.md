# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/fbsr.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/fbsr.h`
- Purpose: ABI for framebuffer suspend/resume (FBSR) memory allocation and region transfer.
- Important symbols: `rpc_alloc_memory_v13_01`, `pte_desc`, `NV2080_CTRL_INTERNAL_FBSR_INIT_PARAMS`, `...SEND_REGION_INFO_PARAMS`, many `NVOS02_FLAGS_*`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: consumed by r535/r570 FBSR code to describe system-memory mirrors and per-region transfer state during suspend.
- Risks: bitfields in `pte_desc` and `NVOS02_FLAGS_*` are highly layout-sensitive; flexible PTE/PDE arrays can be mis-sized easily.
- Study notes: complements `gsp.c` suspend metadata flow; this header describes the actual memory objects/regions, not just SR meta blobs.
