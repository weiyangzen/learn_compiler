# Research: sources/bpf-next/drivers/dma/dw/acpi.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/acpi.c`
- ACPI DMA-controller registration helper for the AHB DMAC family, providing an ACPI filter that converts `acpi_dma_spec` into `struct dw_dma_slave` parameters and delegates matching to `dw_dma_filter()`.
- Key functions are `dw_dma_acpi_controller_register()` and `_free()`, guarded by `has_acpi_companion()`.
- Dependencies: ACPI DMA helpers plus driver-private `dw_dma_chip_pdata` from `internal.h` for default master indices.
- Integration role: optional discovery path layered on top of platform/PCI probes; it exposes the already-registered dmaengine device to ACPI clients.
