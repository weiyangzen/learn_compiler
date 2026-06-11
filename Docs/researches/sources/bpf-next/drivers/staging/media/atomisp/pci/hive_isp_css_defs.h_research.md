# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_defs.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_defs.h`
Large central SoC/CSS definition file covering DDR widths, DMA connections, MMU layout, GP register indices, reset bits, IRQ bit IDs, GP timer signal IDs, streaming-monitor port numbering, and testbench constants. This is the broadest ABI surface in the subset; use it as the authoritative hardware naming map, and expect high breakage if any constant is changed because many other files hardcode against it.
