# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgh100.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgh100.c`
- Purpose: Hopper GH100 VMM backend using “VER3” MMU formats with 64-bit PTEs and 128-bit dual PDEs.
- Important symbols: `gh100_vmm_pgt_pte`, `gh100_vmm_pd0_pte` use `NV_MMU_VER3_*__SIZE`; `gh100_vmm_pde()` converts memory target to VER3 aperture/PCF; `gh100_vmm_valid()` computes VER3 PTE `PCF` from `ro/priv/vol`; `gh100_vmm_desc_{spt,lpt,pd0,pd1}` define mixed 64/128-bit table levels.
- Dependencies: `nvhw/drf.h` and GH100 MMU register/field headers, shared helpers from `gf100/gp100/gv100/tu102`.
- Integration role: plugs into generic `gp100_vmm_new_()` flow but overrides mapping format via `.valid2`, `.page` hierarchy, and TU102-style flush.
- Risks: this file intentionally stops handling compression (`comp` arg unused in `gh100_vmm_valid`); sparse/invalid encodings rely entirely on new VER3 constants; table depth is long and easy to mismatch when auditing address-bit coverage.
