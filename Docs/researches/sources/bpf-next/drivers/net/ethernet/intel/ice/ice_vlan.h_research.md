# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vlan.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vlan.h`
- Purpose: small shared VLAN value type.
- Important symbols: `struct ice_vlan { tpid, vid, prio; }` and `ICE_VLAN(...)` convenience macro.
- Dependencies: only `linux/types.h` and `ice_type.h`.
- Integration role: common value object passed through VLAN ops, prune-filter helpers, and port-VLAN configuration routines.
- Risks: none in this file itself; validation is deferred to callers/helpers.
- Study notes: TPID awareness is explicit here, which matters because DVM code supports multiple outer-tag ethertypes, not just `0x8100`.
