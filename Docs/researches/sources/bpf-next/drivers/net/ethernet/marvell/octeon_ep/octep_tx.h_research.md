# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_tx.h

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_tx.h`
Purpose: PF TX descriptor ABI, SG layout, queue state, offload flags, and stats. Key symbols/config: `struct octep_tx_sglist_desc`, `OCTEP_SGLIST_ENTRIES_PER_PKT`, `struct octep_tx_buffer`, `struct octep_iq`, `struct octep_instr_hdr`, TX offload helpers like `OCTEP_TX_TSO()`, metadata `struct tx_mdata`, and 64-byte descriptor `struct octep_tx_desc_hw`. Dependencies/integration: used by both queue setup/completion logic and the netdev transmit path. Risks/study notes: bitfield layout, 64-byte descriptor sizing, and the comment about ESR byte swapping make this hardware ABI rather than ordinary in-memory structs; `IQ_INSTR_SPACE()` assumes ring sizes support mask arithmetic.
