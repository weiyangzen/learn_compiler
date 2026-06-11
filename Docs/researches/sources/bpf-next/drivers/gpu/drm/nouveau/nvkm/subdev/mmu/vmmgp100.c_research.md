# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgp100.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgp100.c`
- Purpose: Pascal-era VMM backend with new PTE/PDE bit layout, optional PFN-backed mappings, compression-line handling, and fault replay/cancel methods.
- Important symbols: `gp100_vmm_pgt_*` and `gp100_vmm_pd0_*` handle 64-bit PTEs and 128-bit PDE pairs; `*_pfn`, `*_pfn_clear`, `*_pfn_unmap` DMA-map host PFNs into GPU-visible entries; `gp100_vmm_valid()` parses `ifc00d` args, supports optional `.valid2`; `gp100_vmm_mthd()` exposes replay/cancel VMM methods.
- Dependencies: kernel DMA API, GR context-switch helpers, GSP-RM detection, FB/timer/gr headers, `nvif_unpack()` ABI structs.
- Integration role: major shared base for `gv100`, `tu102`, `gh100`, and `gp10b`; introduces replay state stored in `vmm->replay`.
- Risks: PFN paths do DMA mapping/unmapping directly from page-table updates, so stale valid bits leak DMA mappings; compression behavior changes when GSP-RM is absent; fault cancel relies on matching GR context instance encoding exactly.
