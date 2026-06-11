# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_gem.h

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_gem.h`
- Defines `struct rockchip_gem_object`, extending `drm_gem_object` with CPU mapping, DMA/IOMMU addresses, `drm_mm_node`, page array, SG table, and mapped size.
- Exposes the Rockchip GEM API surface for PRIME, allocation/free, and dumb-buffer creation; `to_rockchip_obj()` is the central cast helper.
- Integration role is cross-cutting: scanout code reads `dma_addr`, PRIME paths consume `sgt`, and mmap/vmap use `kvaddr`/`pages`. Study note: field semantics are backend-dependent, so readers must not assume both DMA and page-backed fields are valid.
