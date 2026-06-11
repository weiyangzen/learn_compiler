# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/chain_mode.c

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/chain_mode.c`
Purpose: chained-descriptor mode helpers for stmmac TX/RX, separate from ring mode. Important symbols: `jumbo_frm()` fragments a large linear SKB across chained descriptors; `init_dma_chain()` links `des3` pointers; `refill_desc3()` and `clean_desc3()` restore chain links when hardware timestamping reuses `des3`. Dependencies/integration: exported as `chain_mode_ops` consumed through the stmmac mode abstraction, and relies on `stmmac_prepare_tx_desc`, descriptor structs, and queue bookkeeping from the core. Risks/study notes: `jumbo_frm()` can partially map descriptors and return `-1` without local rollback logic in this file, so callers must handle cleanup correctly; timestamping mutates `des3`, which is a subtle hardware quirk this code explicitly compensates for.
