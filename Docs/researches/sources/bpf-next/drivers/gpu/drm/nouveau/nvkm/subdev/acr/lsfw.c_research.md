# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/lsfw.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/lsfw.c`
Loader and lifetime manager for LS falcon firmware entries inside ACR. It creates/destroys `nvkm_acr_lsfw`, loads combinations of `sig/image/desc`, derives bootloader/app sizing from LS descriptors, handles secure-bootloader metadata for v2 descriptors, and also supports alternate `bl+inst+data+sig` packing paths. This file is the bridge from on-disk firmware artifacts to WPR-ready per-falcon records; the main risk is many format variants with subtly different field conventions.
