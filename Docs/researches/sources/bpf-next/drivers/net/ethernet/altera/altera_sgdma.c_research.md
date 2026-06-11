# Research: sources/bpf-next/drivers/net/ethernet/altera/altera_sgdma.c

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/altera/altera_sgdma.c`
- Backend implementation for classic SGDMA: descriptor setup, DMA reset, RX/TX queue bookkeeping, descriptor ring kick-off, completion polling, and RX status harvesting.
- Important symbols: `sgdma_initialize()/uninitialize()/reset()`, `sgdma_tx_buffer()`, `sgdma_tx_completions()`, `sgdma_start_rxdma()`, `sgdma_add_rx_desc()`, `sgdma_rx_status()`, plus private helpers for descriptor setup, async read/write, queueing, and busy polling.
- Dependencies: Linux list API plus shared TSE helpers/types from `altera_utils.h`, `altera_tse.h`, and hardware definitions from `altera_sgdmahw.h`.
- Integration role: alternate DMA backend for the same main TSE driver, maintaining software lists of pending TX/RX buffers while using a tiny two-descriptor programmed chain in hardware.
- Risks/study notes: TX path busy-waits up to 100 microseconds; RX restart logic is subtle and tied to descriptor ownership bits plus CSR status; list-backed software queues mean concurrency rules are external and must be respected by callers.
