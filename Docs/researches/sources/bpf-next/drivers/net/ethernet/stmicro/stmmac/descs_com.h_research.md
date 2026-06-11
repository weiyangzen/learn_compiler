# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/descs_com.h

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/descs_com.h`
Purpose: inline helpers that encode ring-vs-chain and normal-vs-enhanced descriptor formatting rules. Important symbols: `ehn_desc_rx_set_on_ring`, `norm_set_tx_desc_len_on_ring`, `ehn_desc_rx_set_on_chain`, `ndesc_tx_set_on_chain`, etc. Dependencies/integration: these are low-level building blocks used by descriptor setup code elsewhere in the stmmac subsystem. Risks/study notes: length splitting rules differ between enhanced and normal descriptors (`4KiB` vs `2KiB-1` practical buffer1 limit); correctness depends on callers already knowing which descriptor model and mode are active.
