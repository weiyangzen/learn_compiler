# Research: sources/bpf-next/drivers/net/ethernet/altera/altera_msgdma.c

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/altera/altera_msgdma.c`
- Backend implementation for Altera TSE when using mSGDMA: reset, IRQ control, RX descriptor submission, TX descriptor submission, completion counting, and RX status extraction.
- Important symbols: `msgdma_reset()`, IRQ enable/disable/clear helpers, `msgdma_tx_buffer()`, `msgdma_tx_completions()`, `msgdma_add_rx_desc()`, and `msgdma_rx_status()`.
- Dependencies: shared helpers/types from `altera_utils.h`, `altera_tse.h`, and the descriptor/register definitions in `altera_msgdmahw.h`.
- Integration role: one pluggable DMA engine implementation selected by the higher-level TSE driver to move packet buffers between memory and MAC.
- Risks/study notes: `msgdma_initialize()` and `msgdma_start_rxdma()` are no-ops, so upper layers must not assume active programming there; completion logic infers readiness from CSR fill levels and busy state, which is easy to misread during debugging.
