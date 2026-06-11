# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/dual_vxlan_bridge.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/dual_vxlan_bridge.sh`
Complex topology builder for two independent local bridges (`br1` 802.1ad, `br2` 802.1d) connected over routed underlay to remote VxLAN bridges inside two namespaces; currently it only runs `ping_ipv4`. It depends on `lib.sh`, namespace helpers, manual `bridge fdb append` flood entries, and a configurable `VXPORT`; its main study value is topological composition of mixed bridge modes and VxLAN peers, not test breadth.
