# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_tx.c

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_tx.c`
Purpose: PF TX queue allocation, completion processing, and cleanup. Key symbols/config: `octep_iq_process_completions()`, `octep_iq_free_pending()`, `octep_clean_iqs()`, `octep_setup_iqs()`, and `octep_free_iqs()`. Dependencies/integration: relies on chip-specific `oct->hw_ops.update_iq_read_idx()` to learn device progress, and mirrors the DMA mapping/SG layout defined in `octep_tx.h` and the enqueue logic in `octep_main.c`. Risks/study notes: completion and forced-cleanup paths must exactly match the descriptor/SG mapping pattern produced by transmit, and queue restart behavior depends on consistent `flush_index`, `host_write_index`, and `IQ_INSTR_SPACE()` semantics.
