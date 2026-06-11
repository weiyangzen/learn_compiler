# Research: sources/bpf-next/drivers/iommu/amd/debugfs.c

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/iommu/amd/debugfs.c`
- Purpose: optional DebugFS exposure for AMD IOMMU internals: MMIO registers, PCI capability registers, command buffer contents, device-table entries, and IRQ remap tables.
- Important symbols/configuration: global `amd_iommu_debugfs` root under the generic IOMMU debugfs tree; per-IOMMU files `mmio`, `capability`, `cmdbuf`; global selector file `devid` storing an SBDF in `sbdf`, then readers `devtbl` and `irqtbl`; dump helpers `dump_dte()`, `dump_32_irte()`, `dump_128_irte()`.
- Dependencies: `CONFIG_AMD_IOMMU_DEBUGFS`, PCI config access, core AMD tables/macros, and generic IRQ remapping state from `../irq_remapping.h`.
- Integration role: strictly diagnostic; it gives operators and developers direct visibility into programmed hardware/software tables.
- Risks: `sbdf` is a global mutable selector, so reads are not per-open/per-reader. Bounds checks exist, but this still exposes sensitive low-level state and is explicitly not for production use. Output interpretation depends on current `amd_iommu_guest_ir` mode.
- Study notes: useful for understanding runtime state layout because it prints the exact packed DTE/IRTE words the hardware sees.
