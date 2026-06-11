# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_resc.c

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_resc.c`
- Purpose: resource planning and reservation layer. It derives default RX/TX/NQ/stat/RSS/VNIC counts from firmware limits, shared-channel policy, and optional auxiliary/RDMA reservations, then asks firmware to reserve those resources.
- Important symbols: `bnge_reserve_rings()`, `bnge_fix_rings_count()`, `bnge_alloc_irqs()`, `bnge_net_init_dflt_config()`, `bnge_aux_init_dflt_config()`, `bnge_cal_nr_rss_ctxs()`, `bnge_get_rxfh_indir_size()`, and helpers for RSS indirection defaults and auxiliary MSI-X/stat-context budgeting.
- Dependencies/integration: consumes hardware caps populated by HWRM queries and updates `bd->tx_nr_rings`, `bd->rx_nr_rings`, `bd->nq_nr_rings`, `bd->hw_resc`, `bd->rss_indir_tbl`, and auxiliary-resource fields later consumed by `bnge_netdev.c`.
- Risks/study notes: ring-count adjustment logic differs for shared and separate channels; in shared mode the meaning of “max” is not the same as total RX+TX completion demand. Resource reservation can shrink previously requested counts, and that propagates into RSS table sizing and queue topology.
