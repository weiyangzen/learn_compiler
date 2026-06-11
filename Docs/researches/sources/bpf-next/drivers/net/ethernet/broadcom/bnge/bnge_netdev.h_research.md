# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_netdev.h

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_netdev.h`
- Purpose: central data-plane header defining descriptor formats, software ring state, VNIC/filter objects, stats buffers, queue mappings, and netdevice-private state.
- Important symbols: on-wire structs `tx_bd`, `rx_bd`, `tx_cmp`, software buffer records `bnge_sw_{tx,rx,rx_agg}_bd`, queue/ring structs (`bnge_cp_ring_info`, `bnge_nq_ring_info`, `bnge_rx_ring_info`, `bnge_tx_ring_info`, `bnge_napi`), `bnge_vnic_info`, `bnge_net`, and many ring-indexing macros.
- Dependencies/integration: includes `bnge_hw_def.h` and `bnge_link.h`; used broadly by netdev, resource, HWRM, and memory-management code. It also embeds hardware stats layouts from HSI via offset macros.
- Risks/study notes: this header is the structural glue of the driver, so field ownership matters. Many macros assume power-of-two ring masks and page-sized descriptor blocks. `bnge_tpa_info` and aggregation state indicate heavy dependence on TPA/GRO offload semantics.
