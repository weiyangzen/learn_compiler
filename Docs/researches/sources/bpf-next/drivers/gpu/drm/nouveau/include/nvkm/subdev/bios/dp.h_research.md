# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/dp.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/dp.h`
DisplayPort-specific BIOS parsing. `nvbios_dpout` carries type/mask/flags, five script addresses, and link-compare info; `nvbios_dpcfg` carries training parameters like pre-emphasis and link settings. Integration role is DP link-training policy sourced from VBIOS. Risk is ABI sensitivity of training-script selection.
