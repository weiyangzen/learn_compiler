# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/vmm.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/vmm.h`
- Purpose: VASpace and page-directory control ABI.
- Important symbols: `FERMI_VASPACE_A`, `NV_VASPACE_ALLOCATION_PARAMETERS`, split-VAS constants, `NV90F1_CTRL_VASPACE_COPY_SERVER_RESERVED_PDES_PARAMS`, `NV0080_CTRL_DMA_SET/UNSET_PAGE_DIRECTORY_PARAMS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: consumed directly by `vmm.c` when creating RM-backed virtual address spaces and syncing reserved PDEs or external page directories.
- Risks: page-table level descriptions and split-VAS constants are correctness-critical; wrong `pageShift` or `physAddress` values could desynchronize host and RM VM views.
- Study notes: this is the bridge between nvkm VMM objects and RM’s own VASpace bookkeeping.
