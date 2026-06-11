# Research: sources/bpf-next/arch/sh/drivers/dma/dma-api.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/dma/dma-api.c`
Purpose: core registry and user-facing API for SH legacy DMA controllers. Key symbols: `registered_dmac_list`, `get_dma_info()`, `get_dma_channel()`, `request_dma()`, `free_dma()`, `dma_xfer()`, `register_dmac()`, `unregister_dmac()`, `/proc/dma`. Dependencies/integration: built around `struct dma_info`/`dma_ops`, creates platform devices and per-channel sysfs files via `dma_create_sysfs_files()`. Risks/study notes: many call paths assume `get_dma_info()` and channel lookup succeed; `request_dma()` does not guard against `channel == NULL`; channel numbering intentionally reassigns virtual channels across all registered DMACs.
