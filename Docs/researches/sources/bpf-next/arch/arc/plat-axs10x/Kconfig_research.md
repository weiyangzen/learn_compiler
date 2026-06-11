# Research: sources/bpf-next/arch/arc/plat-axs10x/Kconfig

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/plat-axs10x/Kconfig`
Purpose: platform configuration menu for Synopsys AXS10x boards. Important symbols are `ARC_PLAT_AXS10X`, subordinate `AXS101` and `AXS103`, and selected features such as `DW_APB_ICTL`, `GPIO_DWAPB`, `HAVE_PCI`, and architecture-conditioned daughtercard selection. Integration role: this controls which platform support file is built and which DT compatibility the kernel expects. Study note: `AXS101` is ARCompact-only while `AXS103` is ARCv2-only, matching the split seen in platform C code.
