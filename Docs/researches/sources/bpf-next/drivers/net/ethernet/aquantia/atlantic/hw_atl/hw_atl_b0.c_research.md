# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0.c

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0.c`
- Purpose: B0-generation hardware backend with richer feature support: multi-TC QoS, VLAN RX/TX offload, LRO, PTP clocking/timestamps/GPIO, loopback, per-TC rate limits, thermal sensor access, and module EEPROM reads, in addition to the core A0-like ring/IRQ/filter work.
- Important symbols/config: capability presets `hw_atl_b0_caps_*`; QoS/rate-limit setup in `hw_atl_b0_hw_qos_set` and `hw_atl_b0_hw_init_tx_tc_rate_limit`; enhanced RX/TX descriptor handling; PTP helpers such as `hw_atl_b0_get_ptp_ts`, `hw_atl_b0_adj_clock_freq`, `hw_atl_b0_get_sync_ts`, `hw_atl_b0_rx_extract_ts`, `hw_atl_b0_extract_hwts`; exported ops table `hw_atl_ops_b0`.
- Dependencies/integration: selected by PCI probe for B0/B1-class devices; called via `aq_hw_ops` from NIC/PTP/ring code; PHY register helpers are used for some PTP/external timestamp functions.
- Risks/study notes: this file is the main hardware feature delta from A0; descriptor TX path interleaves GSO and VLAN context descriptors; RX logic supports stripped VLAN tags and LRO chain reconstruction; rate-limit math depends on link speed and TC masks; several helpers send firmware requests, so clock behavior spans hardware and firmware responsibilities.
