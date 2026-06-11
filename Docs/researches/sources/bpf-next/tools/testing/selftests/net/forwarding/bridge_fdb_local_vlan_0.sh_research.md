# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_fdb_local_vlan_0.sh

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_fdb_local_vlan_0.sh`
- Purpose: tests `fdb_local_vlan_0` bridge behavior, especially MAC sharing between VLAN 0 and per-VLAN local FDB entries on 802.1d and 802.1q bridges.
- Important symbols/configuration: five test cases split by vlan_filtering and sharing toggle; helpers `adf_bridge_create()`, `check_fdb_local_vlan_0_support()`, `check_mac_presence()`, `do_end_to_end_test()`, `nonexistent_fdb_test()`, `misleading_fdb_test()`, and `change_mac()`.
- Dependencies: forwarding `lib.sh` and its `adf_*` helpers; `bridge`; `jq`; `tc` counters; `$MZ` traffic generator.
- Integration role: validates both control-plane FDB layout and data-plane forwarding when bridge or port MACs are shared through VLAN 0 lookups.
- Risks: heavily depends on helper-library behavior and TC counters. The tests intentionally mutate interface MACs and bridge options mid-run, so cleanup correctness matters.
- Study notes: the core distinction is whether local MACs appear duplicated per VLAN or shared via VLAN 0, and whether that sharing participates only in local-address fallback rather than arbitrary VLAN-aware lookup.
