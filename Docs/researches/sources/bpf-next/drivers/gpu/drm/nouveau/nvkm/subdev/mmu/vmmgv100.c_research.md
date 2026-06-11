# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgv100.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgv100.c`
- Purpose: Volta GV100 VMM variant mostly reusing GP100 logic but expanding join programming.
- Important symbols: `gv100_vmm_join()` first runs `gp100_vmm_join()`, then mirrors page-directory base/mask data into a 64-entry structure at `0x2a0..0x2a8`; `gv100_vmm` keeps GP100 validity/flush/methods.
- Dependencies: GP100 join path and VMM descriptors.
- Integration role: upgrades instance-memory programming for Volta hardware while preserving Pascal-style map formats.
- Risks: join writes a hard-coded 64-slot table with only bit 0 enabled in `mask`; any undocumented slot semantics are opaque from this file alone.
