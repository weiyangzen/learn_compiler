# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fltr.c

Source group: `group-002499-38d8552a3183`
Grouped report: `Docs/researches/groups/group-002499-38d8552a3183_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fltr.c`
- Purpose: small helper layer for VSI filter and promiscuous-mode operations.
- Important symbols/config:
  `ice_fltr_add_entry_to_list` builds temporary `ice_fltr_list_entry` objects.
  `ice_fltr_prepare_mac`/`_vlan`/`_eth` and the broadcast variant centralize one-shot list creation, lower-level add/remove call, and cleanup.
  promiscuous wrappers (`ice_fltr_set_*promisc`, `ice_fltr_clear_*promisc`) call underlying HW helpers and emit device-level errors.
- Dependencies: depends on `ice.h`, `ice_fltr.h`, lower-layer filter operations (`ice_add_mac`, `ice_add_vlan`, `ice_add_eth_mac`, etc.), and netdev multicast/unicast unsync helpers.
- Integration role: ergonomic wrapper around lower-level switch-filter APIs; higher VSI-management code can request MAC/VLAN/ethertype filter changes without constructing lists manually.
- Risks:
  the layer is intentionally thin, so most semantics/errors come from underlying filter APIs;
  allocations use `GFP_ATOMIC` for list entries, which can fail under pressure;
  temporary-list pattern is safe but easy to duplicate incorrectly elsewhere.
- Study notes: this file is mostly plumbing. The useful pattern is “prepare temp list -> invoke bulk HW op -> free temp list”, reused for MAC/VLAN/ethertype operations.
