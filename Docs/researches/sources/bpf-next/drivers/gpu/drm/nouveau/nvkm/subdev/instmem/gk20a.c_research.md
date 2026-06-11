# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/gk20a.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/gk20a.c`
- Purpose: Tegra GK20A instmem backend implemented on system memory, with dual DMA/IOMMU allocation strategies and cached CPU mappings.
- Important symbols/config: `gk20a_instobj_*` structures, DMA vs IOMMU acquire/release/map/dtor paths, LRU-managed `vaddr` recycling, `gk20a_instobj_new()`, and `gk20a_instmem_new()`.
- Dependencies: Tegra device hooks, MMU/IOMMU, LTC flush/invalidate, DMA API, page allocation, and generic instmem framework.
- Integration role: special-case backend for GPUs without dedicated VRAM/RAM subdevice, preserving GPU-visible contiguity and CPU coherency manually.
- Risks: high complexity around mapping lifetime, IOMMU-bit encoding, and L2 flush/invalidate semantics; destructor paths must unwind partially built objects carefully; CPU mapping pressure is capped at 1 MB and reclaimed lazily.
- Study notes: this is the densest file in the subset. The key design split is DMA-contiguous fallback vs IOMMU-backed scatter allocation with a GPU virtual aperture.
