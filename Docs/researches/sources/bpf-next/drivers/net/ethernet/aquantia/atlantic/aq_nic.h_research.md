# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_nic.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_nic.h`
- Purpose: main NIC-facing public header defining device config/state and exported control APIs for the rest of the driver.
- Important symbols/config: `struct aq_nic_cfg_s` is the central runtime config object; `struct aq_nic_s` holds rings, vectors, hw/fw ops, timers, IRQ bookkeeping, PTP/MACSEC state, multicast/VLAN/filter state; flow-control enums `aq_fc_mode`; flags like `AQ_NIC_LINK_DOWN`, `AQ_NIC_PTP_DPATH_UP`; ring/queue mapping macros `AQ_NIC_CFG_TCVEC2RING` and `AQ_NIC_RING2QMAP`.
- Dependencies/integration: pulls in `aq_rss.h`, `aq_hw.h`, Linux net/XDP headers, and forward-declares ring/vector/PTP/filter types so the whole driver can share one NIC abstraction.
- Risks/study notes: queue-mapping macros are foundational and easy to misuse when `tc_mode` changes; `aq_nic_s` mixes slow-path control, IRQ state, and data-path pointers, so lifetime rules matter; filter bookkeeping fields in `aq_hw_rx_fltrs_s` are shared with PTP/filter code and deserve cross-file tracing.
