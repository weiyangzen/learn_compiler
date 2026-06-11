# Research: sources/bpf-next/drivers/net/ethernet/amd/mvme147.c

Source group: `group-002386-a482205d3fbf`
Grouped report: `Docs/researches/groups/group-002386-a482205d3fbf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/mvme147.c`
Purpose/integration: Single-board MVME147 wrapper around generic `7990.h` LANCE support, with fixed onboard base addresses, boot-time MAC extraction, private DMA-buffer allocation (`__get_dma_pages` for 32 KiB), and board-level interrupt enable/disable via PCC registers. Like `hplance.c`, most packet/ring logic lives in the unseen generic 7990 code.
Risks/study notes: Probe allocates the 32 KiB shared buffer with `GFP_ATOMIC`, which is unusually restrictive for non-interrupt context and can fail unnecessarily; the design also assumes exactly one onboard device via a global pointer. The visible file is best read as platform glue that supplies memory, IRQ, endian, and register-access hooks to a shared LANCE implementation.
