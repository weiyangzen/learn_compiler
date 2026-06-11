# Research: sources/bpf-next/net/bridge/br_vlan_options.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/br_vlan_options.c`
Purpose: handles mutable per-VLAN and per-range options after the VLAN entries exist, including state, tunnel mapping, multicast knobs, neighbor suppression, and global bridge-VLAN options.

Important symbols/configuration: `br_vlan_opts_eq_range()` and `br_vlan_global_opts_can_enter_range()` decide when adjacent VLANs can be coalesced in dumps/notifications; `br_vlan_process_options()` applies per-entry or per-range option updates; `br_vlan_rtm_process_global_options()` handles nested `BRIDGE_VLANDB_GLOBAL_OPTIONS`; conditional IGMP/MLD support is guarded by `CONFIG_BRIDGE_IGMP_SNOOPING`.

Dependencies and integration: depends on netlink attribute schemas (`BRIDGE_VLANDB_ENTRY_*`, `BRIDGE_VLANDB_GOPTS_*`), multicast control helpers, MST helpers, tunnel helpers, and `br_vlan_notify()` from `br_vlan.c` for post-change notifications.

Risks: option processing assumes the whole range exists and is usable; partial-range failure returns early after some earlier VLANs may already be updated; state modification is blocked under kernel STP or MST, so callers must handle `-EBUSY`; nested netlink parsing and range semantics are easy places for ABI regressions.

Study notes: distinguish “per VLAN entry” options from “global VLAN options on the bridge master.” Range coalescing logic is important because it shapes dump/notify behavior and constrains equality semantics.
