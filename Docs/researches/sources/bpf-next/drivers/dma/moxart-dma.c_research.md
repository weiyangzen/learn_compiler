# Research: sources/bpf-next/drivers/dma/moxart-dma.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/moxart-dma.c`
- Purpose: MOXART APB DMA slave-DMA driver with four channels, `virt-dma` queueing, and explicit SG stepping in the IRQ handler.
- Important symbols: `moxart_desc` is a flexible-array virtual descriptor carrying copied SG entries, transfer direction, device address, and an encoded element-size selector `es`; `moxart_slave_config()` programs width, increment mode, and request-line selection into the controller’s `CTRL`; `moxart_dma_start_sg()` programs one SG fragment at a time and `moxart_dma_interrupt()` advances `sgidx` until completion.
- Dependencies/integration: DT xlate supplies the handshake line number; driver supports slave SG only, exposes residue through `moxart_tx_status()`, and uses a single shared IRQ for all four channels.
- Risks/study notes: cycle accounting looks suspect because `moxart_set_transfer_params()` uses `len >> sglen_div` where `sglen_div` is bytes-per-element, not log2(bytes); the in-flight residue path mirrors this with `completed_cycles << es_bytes[...]`; `moxart_dma_interrupt()` always returns `IRQ_HANDLED`, so it assumes the line is dedicated.
