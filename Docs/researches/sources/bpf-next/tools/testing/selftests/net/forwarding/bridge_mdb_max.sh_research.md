# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mdb_max.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mdb_max.sh`
Large test matrix for `mcast_n_groups` / `mcast_max_groups` across three bridge modes: plain 802.1d, VLAN-aware 802.1Q, and per-VLAN snooping (`mcast_vlan_snooping 1`), with separate configuration-path (`cfg*`) and control-packet-path (`ctl*`) entry creation. It relies on JSON output from `bridge -j`, `jq`, Mausezahn-generated IGMP/MLD reports, and dmesg warning checks; study it for the distinction between port-wide and per-VLAN accounting, and note the timing/global-state sensitivity around kernel warnings and partial control-path commits.
