# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/dma-if.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/dma-if.c`
Purpose: shared DMA buffer management for ISHTP client transfers, including coherent RX/TX allocation and a slot allocator over the TX buffer. Important symbols: `ishtp_cl_alloc_dma_buf()`, `ishtp_cl_free_dma_buf()`, `ishtp_cl_get_dma_send_buf()`, and `ishtp_cl_release_dma_acked_mem()`.

Dependencies/integration: operates on DMA-related fields inside `struct ishtp_device`; consumed by client TX code and HBM DMA ACK handling. Risks/study notes: allocator is simple first-fit over a byte map of 4 KiB slots, so fragmentation and size type limits matter; `ishtp_cl_release_dma_acked_mem()` takes `uint8_t size`, which is notable because other paths move larger lengths and merits careful ABI/range review.
