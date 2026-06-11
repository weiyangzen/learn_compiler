# Research: sources/bpf-next/drivers/dma/acpi-dma.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/acpi-dma.c`
- Purpose: ACPI DMA helper layer that registers DMA controllers, parses CSRT for request-line metadata, and resolves `FixedDMA` resources into DMAengine channels; key APIs are `acpi_dma_controller_register/free()`, `acpi_dma_request_slave_chan_by_index/name()`, and `acpi_dma_simple_xlate()`.
- Dependencies/integration: ACPI-side analogue to OF DMA helpers, built around a global controller list protected by `acpi_dma_lock`; controller drivers plug in a translation callback and client drivers request channels by name or index. Risks/study notes: CSRT matching is based on MMIO base plus IRQ, `tx`/`rx` names fall back to indices 0/1, and “no request-line info” is encoded as both base/end being zero, which is a sentinel worth verifying against firmware expectations.
