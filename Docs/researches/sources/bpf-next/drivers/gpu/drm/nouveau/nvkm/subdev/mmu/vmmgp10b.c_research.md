# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgp10b.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgp10b.c`
- Purpose: GP10B/Tegra Pascal VMM specialization.
- Important symbols: `gp10b_vmm` reuses GP100 logic but switches to `gk20a_vmm_aper` and Tegra page capability masks (`SxHx` everywhere); `gp10b_vmm_new()` delegates to `gp100_vmm_new_()`.
- Dependencies: GP100 shared implementation and GK20A aperture rules.
- Integration role: thin policy layer adapting Pascal table formats to Tegra memory.
- Risks: PFN/replay/method support is inherited wholesale; only aperture and capability masks differ, so platform mismatches are easy to miss.
