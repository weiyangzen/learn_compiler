# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/acr.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/acr.h`
Authenticated code region / secure firmware manager. `struct nvkm_acr` tracks lists of managed firmware descriptors, WPR memory, VMM/inst objects, and bootstrap state; enums identify managed falcons; `nvkm_acr_lsfw` and `nvkm_acr_lsf_func` encode secure-loader metadata, signatures, bootloader placement, and bootstrap hooks. Integration role is secure boot/loading of Falcon firmware. Risks are high because the structures encode firmware layout, signatures, and boot policy directly.
