# Research: sources/bpf-next/drivers/iommu/omap-iommu-debug.c

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/omap-iommu-debug.c`
- Purpose: debugfs support for OMAP IOMMUs, exposing live register dumps, TLB contents, and software page-table contents for diagnosis.
- Important symbols: `omap_iommu_debugfs_add()/remove()` manage per-IOMMU debugfs directories; `debug_read_regs()` and `omap_iommu_dump_ctx()` dump selected MMU registers; `tlb_show()` and `pagetable_show()` use seq_file helpers.
- Debug views: `regs` reads a fixed list of MMU registers through `iommu_read_reg`; `tlb` snapshots valid `cr_regs` entries after saving/restoring the hardware TLB lock; `pagetable` walks first- and second-level OMAP I/O page tables under `page_table_lock`.
- Dependencies/integration: relies on runtime PM around register/TLB access, debugfs, seq_file, and OMAP-specific helpers/macros from `omap-iopgtable.h` and `omap-iommu.h`.
- Risks: access is denied with `-EPERM` when the IOMMU is detached (`!obj->domain`), so debugfs visibility does not imply operational availability. Register dumping allocates a buffer sized by user `count`; output truncates silently if too small.
- Study notes: this file is purely observability. It is useful for understanding the OMAP driver's runtime state, especially TLB CAM/RAM pairs and page-table layout, but it does not participate in mapping or fault handling logic.
