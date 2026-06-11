# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgm20b.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgm20b.c`
- Purpose: Tegra GM20B VMM variant reusing GM200 sparse/layout logic but Tegra-only apertures.
- Important symbols: `gm20b_vmm_{16,17}` swap `.aper = gk20a_vmm_aper` and narrower page capability masks (`SxHC/SxHx`); `gm20b_vmm_new[_fixed]()` mirror GM200 constructors.
- Dependencies: GM200 descriptors/join path plus GK20A aperture callback.
- Integration role: generation glue for Tegra Maxwell using desktop table formats with non-desktop memory policy.
- Risks: same split-constructor behavior as GM200; inherits compression validation from GF100 even though target space is constrained.
