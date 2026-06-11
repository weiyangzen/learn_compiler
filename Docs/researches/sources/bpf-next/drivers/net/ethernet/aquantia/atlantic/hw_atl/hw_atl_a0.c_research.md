# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0.c

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0.c`
- Purpose: A0-generation hardware backend implementing `aq_hw_ops` for reset, init, RSS/offload setup, descriptor programming, IRQ control, packet filtering, multicast programming, and interrupt moderation.
- Important symbols/config: capability presets `hw_atl_a0_caps_*`; core ops such as `hw_atl_a0_hw_init`, `hw_atl_a0_hw_ring_tx_xmit`, `hw_atl_a0_hw_ring_rx_receive`, `hw_atl_a0_hw_interrupt_moderation_set`; exported ops table `hw_atl_ops_a0`.
- Dependencies/integration: consumed through `aq_hw_ops` selected in PCI probe; programs hardware based on `aq_nic_cfg`, RSS params, ring structures, and firmware ops.
- Risks/study notes: A0 supports only one TC (`HW_ATL_A0_TC_MAX 1`) and fewer advertised features than B0; RX receive path contains legacy/workaround logic for early descriptors and small-packet checksum behavior; TX path has no VLAN-context handling, unlike B0.
