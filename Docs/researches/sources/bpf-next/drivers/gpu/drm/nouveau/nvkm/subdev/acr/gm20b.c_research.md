# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gm20b.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gm20b.c`
Tegra GM20B ACR variant. It reuses most GM200 logic but allocates WPR inside preexisting hardware bounds, uses a different bootloader descriptor format (`flcn_bl_dmem_desc`), and sets the ucode blob base/size directly in `gm20b_acr_load_setup()`.
