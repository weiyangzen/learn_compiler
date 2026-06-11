# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hw_def.h

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hw_def.h`
- Purpose: hardware-facing bitfield catalog for BNGE TX descriptors, RX completions, TPA start/end completions, aggregate completions, and async event decoding. It is the ABI contract layer between driver code and firmware/NIC rings.
- Important symbols: `struct tx_bd_ext`, `struct rx_cmp`, `struct rx_cmp_ext`, `struct rx_agg_cmp`, `struct rx_tpa_start_cmp{,_ext}`, `struct rx_tpa_end_cmp{,_ext}` plus helpers such as `TX_CMP_SQ_CONS_IDX()`, `RX_CMP_L4_CS_OK()`, `RX_CMP_V3_HASH_TYPE()`, `TPA_START_AGG_ID()`, `TPA_END_AGG_BUFS()`.
- Dependencies/integration: relies on kernel endian helpers and on HSI constants such as `ASYNC_EVENT_CMPL_*`; higher layers in `bnge_netdev.h` and RX/TX paths use these masks to build descriptors and decode completions/RSS/VLAN/checksum state.
- Risks/study notes: most helpers assume exact little-endian field layout and correct version interpretation; several macros branch on capability bits from other files (`BNGE_RSS_CAP_RSS_TCAM`), so descriptor parsing correctness depends on negotiated firmware capabilities.
