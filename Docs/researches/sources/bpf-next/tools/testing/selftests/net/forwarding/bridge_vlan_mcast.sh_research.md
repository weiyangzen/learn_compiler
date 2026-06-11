# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_vlan_mcast.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_vlan_mcast.sh`
Per-VLAN multicast snooping control-plane test for `bridge vlan global` options and per-port VLAN router state, validating query generation, timer knobs, MDB join/leave behavior in VLAN 10, router-port flooding, and automatic disable when `vlan_filtering` is turned off. It depends on `jq`, `tc` counters, bridge xstats, and autojoin-based IGMP; the integration role is validating the VLAN-scoped multicast control surface rather than generic bridge forwarding.
