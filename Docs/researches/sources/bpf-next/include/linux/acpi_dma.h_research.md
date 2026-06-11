# Research: sources/bpf-next/include/linux/acpi_dma.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/acpi_dma.h`
- Purpose: ACPI-side DMA controller/channel discovery helpers analogous to OF DMA support.
- Important symbols/configuration: `struct acpi_dma_spec` describes per-slave request/channel IDs; `struct acpi_dma` represents a registered controller and its translation callback; registration helpers and slave-channel lookup by index/name are active only with `CONFIG_DMA_ACPI`; `acpi_dma_simple_xlate()` is a generic translator.
- Dependencies/integration: builds on DMAengine (`struct dma_chan`, `dma_filter_fn`) and device core.
- Risks: feature-off stubs return `-ENODEV` or `ERR_PTR(-ENODEV)`; translation policy is delegated to controller callbacks, so request-line interpretation is controller-specific.
- Study notes: this header is infrastructure-level; most real behavior lives in controller registration and `_DMA`/CSRT parsing code elsewhere.
