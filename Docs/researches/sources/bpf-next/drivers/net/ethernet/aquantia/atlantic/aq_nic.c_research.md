# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_nic.c

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_nic.c`
- Purpose: top-level NIC lifecycle and policy layer for the Atlantic driver. It owns default config, netdev registration, vector/ring bring-up/teardown, link-state handling, packet submission, stats export, QoS/PTP/MACSEC coordination, and firmware-mediated settings.
- Important symbols/config: module params `aq_itr`, `aq_itr_tx`, `aq_itr_rx`; RSS setup via `aq_nic_rss_init`; vector selection in `aq_nic_cfg_update_num_vecs`; startup defaults in `aq_nic_cfg_start`; link handling in `aq_nic_update_link_status`; TX mapping paths `aq_nic_map_skb` and `aq_nic_map_xdp`; queueing path `aq_nic_xmit` / `aq_nic_xmit_xdpf`; TC/QoS entrypoints `aq_nic_setup_tc_*`.
- Dependencies/integration: dispatches almost everything through `aq_hw_ops` and `aq_fw_ops`; allocates `aq_vec` instances, invokes `aq_ptp_*`, `aq_phy_*`, `aq_macsec_*`, and PCI IRQ helpers; exports ethtool-facing state through regs/stats/link-ksettings helpers.
- Risks/study notes: queue/vector math assumes power-of-two RSS vectors and consistent `AQ_NIC_CFG_TCVEC2RING`/`AQ_NIC_RING2QMAP` mappings; start/stop error paths rely on callers or later teardown for cleanup; TX DMA mapping error unwinds are subtle because context descriptors are encoded in the same ring buffer; PTP is auto-disabled when TC count exceeds `AQ_HW_PTP_TC`; link changes reprogram moderation/PTP/flow-control, so ordering bugs here would be high impact.
