# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/base.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/base.c`
Purpose: core BIOS image access and subdev construction. Important symbols: `nvbios_addr()` handles image0/imaged pointer rebasing and OOB checks, `nvbios_rd08/16/32`, `nvbios_extend`, `nvkm_bios_new`; constructor shadows ROM, discovers image layout, BMP/BIT offsets, and BIOS version fields. Dependencies/integration: central dependency of nearly every BIOS parser; uses `nvbios_shadow()`, `nvbios_image()`, `bit_entry()`, BMP helpers, kernel allocation, and subdev lifecycle hooks. Risks/study: pointer rebasing via `image0_size`/`imaged_addr` is subtle and critical to multi-image BIOS correctness; `nvbios_extend()` preserves previous buffer on alloc failure.
