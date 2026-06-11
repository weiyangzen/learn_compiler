# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-dcb.c

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-dcb.c`
Purpose: DCBNL/PFC support layer for DPAA2 Ethernet. Important symbols: `dpaa2_eth_dcbnl_ieee_getpfc()`, `dpaa2_eth_dcbnl_ieee_setpfc()`, congestion notification programming via `dpaa2_eth_set_pfc_cn()`, and exported `dpaa2_eth_dcbnl_ops`. Dependencies/integration: relies on `struct dpaa2_eth_priv`, DPNI link options/config (`DPNI_LINK_OPT_PFC_PAUSE`), congestion notifications per RX traffic class, and helper functions like `dpaa2_eth_tc_count()` and `dpaa2_eth_set_rx_taildrop()`. Risks: enabling PFC without global pause is allowed but only warned about; DCBX mode setter does not change hardware and merely reports whether the requested mode differs. Study notes: per-priority PFC behavior is implemented by programming queue congestion thresholds, not by generic netdev pause settings alone.
