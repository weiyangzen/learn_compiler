# Research: sources/bpf-next/drivers/iommu/omap-iommu.h

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/omap-iommu.h`
- Purpose: OMAP driver-private header defining runtime structures, register layout, page-size encoding helpers, debugfs hooks, and raw MMIO accessors.
- Important symbols: `struct omap_iommu`, `struct omap_iommu_domain`, `struct omap_iommu_device`, `struct omap_iommu_arch_data`, `struct iotlb_entry`, `struct cr_regs`, `struct iotlb_lock`, `for_each_iotlb_cr`.
- Configuration constants: register offsets (`MMU_*`), IRQ bit masks, CAM/RAM field encodings, DSP syscfg offsets, and conversion macros `bytes_to_iopgsz`, `iopgsz_to_bytes`, `get_cam_va_mask`.
- Dependencies: includes Linux IOMMU core types and bit helpers; debugfs support is compiled out unless `CONFIG_OMAP_IOMMU_DEBUG` is enabled.
- Integration role: shared contract between `omap-iommu.c` and related debug/page-table code; `dev_iommu_priv_*` uses `omap_iommu_arch_data` to bind client devices to one or more OMAP IOMMU instances.
- Risks: raw accessors use `__raw_readl/__raw_writel`, so ordering guarantees depend on caller discipline; many helpers encode hardware semantics directly, so incorrect page-size or bit use propagates into bad translations quickly.
- Study notes: `iotlb_cr_valid()` returns `-EINVAL` on NULL rather than `false`, so callers treat it as truthy/falsy only when non-NULL is guaranteed.
