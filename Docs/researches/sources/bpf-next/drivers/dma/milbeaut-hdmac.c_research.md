# Research: sources/bpf-next/drivers/dma/milbeaut-hdmac.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/milbeaut-hdmac.c`
- Purpose: Socionext Milbeaut HDMAC slave-DMA driver for scatter-gather memory<->device transfers, implemented on top of `virt-dma`.
- Important symbols: `milbeaut_hdmac_desc` owns a copied SG array plus transfer direction; `milbeaut_chan_start()` converts one SG element into channel register state (`DMACA/DMACB/DMACSA/DMACDA`) and uses `slave_id` from OF xlate; `milbeaut_hdmac_interrupt()` advances `sg_cur`, completes the descriptor, and chains into the next queued transfer.
- Dependencies/integration: DT xlate uses `dma_get_any_slave_channel()` and then writes `slave_id`; driver supports pause/resume, `prep_slave_sg`, terminate, residue reporting, and OF DMA registration.
- Risks/study notes: residue math in `milbeaut_hdmac_tx_status()` sets `txstate->residue = -done` for the in-flight SG before adding queued lengths, which looks wrong; remove path explicitly warns that failed `dmaengine_terminate_sync()` can leak resources and return early; SG metadata is copied structurally, so correctness depends on SG DMA fields already being prepared by callers.
