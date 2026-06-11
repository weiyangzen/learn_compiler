# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgk20a.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgk20a.c`
- Purpose: Tegra GK20A VMM variant with a restricted aperture model.
- Important symbols: `gk20a_vmm_aper()` only accepts `NVKM_MEM_TARGET_NCOH`; `gk20a_vmm_{16,17}` reuse GK104 descriptors but expose `NVKM_VMM_PAGE_xxHC/xxHx` capability masks; `gk20a_vmm_new()` delegates to `gf100_vmm_new_()`.
- Dependencies: `core/memory.h` for target enums plus GF100/GK104 shared VMM helpers.
- Integration role: adapts desktop-style VMM tables to Tegra memory topology by constraining valid targets rather than changing mapping logic.
- Risks: any host/VRAM target passed into `gf100_vmm_valid()` will fail through the aperture callback; capability mask changes matter for callers choosing compressible/page types.
