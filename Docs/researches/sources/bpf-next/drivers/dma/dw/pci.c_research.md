# Research: sources/bpf-next/drivers/dma/dw/pci.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/pci.c`
- PCI front-end for the AHB DMAC family: enables the device, maps BAR0, sets the DMA mask, clones per-device preset data, invokes the selected backend probe, and registers ACPI DMA-controller support.
- Important symbols are `dw_pci_probe/remove`, the PCI ID table mapping Intel devices to either `dw_dma_chip_pdata`, `idma32_chip_pdata`, or `xbar_chip_pdata`, and sleep PM hooks that call `do_dw_dma_disable/enable`.
- Dependencies: PCI core plus `internal.h` variant presets and exported helpers from the generic runtime.
- Integration role: this is the enumeration layer that decides which backend-op set is active for a given PCI ID.
- Study note: variant selection is entirely table-driven here; if behavior differs across Intel SKUs, this file is where that fork starts.
