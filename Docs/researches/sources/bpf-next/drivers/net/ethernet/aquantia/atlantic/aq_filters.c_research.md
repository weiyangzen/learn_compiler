# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_filters.c

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_filters.c`
- Purpose: software management plus hardware programming of ethtool RX classification rules for VLAN, EtherType, and L3/L4 flows.
- Important symbols: validation helpers `aq_rule_is_approve`, `aq_check_filter`, `aq_check_rule`; hardware programming paths `aq_add_del_fether`, `aq_add_del_fvlan`, `aq_add_del_fl3l4`; list-management routines `aq_add_rxnfc_rule`, `aq_del_rxnfc_rule`, `aq_get_rxnfc_*`; VLAN rebuild logic `aq_fvlan_rebuild()` and `aq_filters_vlans_update()`.
- Dependencies/integration: called from ethtool handlers in `aq_ethtool.c` and VLAN feature paths in `aq_main.c`; uses `aq_hw_ops` callbacks from `aq_hw.h` plus per-NIC state in `aq_nic_s`.
- Risks: replacement is not transactional, because `aq_update_table_filters()` may delete an existing rule before the new hardware programming succeeds; IPv4 and IPv6 L3/L4 rules are globally mutually exclusive in the shared table; VLAN offload rebuild can intentionally fall back to forced promiscuous behavior when active VLAN count exceeds hardware filter capacity.
