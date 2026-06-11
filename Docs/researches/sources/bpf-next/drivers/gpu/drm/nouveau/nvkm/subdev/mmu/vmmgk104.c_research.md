# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgk104.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgk104.c`
- Purpose: GK104-class VMM specialization mostly reusing GF100 code, with custom large-page-table invalid encoding.
- Important symbols: `gk104_vmm_lpt_invalid()` writes `VALID_FALSE + PRIV` to suppress subordinate SPTEs; descriptor arrays swap this into big-page layouts; `gk104_vmm_{16,17}` are thin wrappers over GF100 behavior.
- Dependencies: shared GF100 symbols (`gf100_vmm_*`) from same subsystem.
- Integration role: minimal delta layer between GF100 and later Maxwell descendants; exported descriptor arrays are reused by Tegra `gk20a`.
- Risks: semantics of “invalid” vs “sparse” are hardware-defined and only documented in comments; almost all behavior is inherited, so bugs may actually live in shared GF100 code.
