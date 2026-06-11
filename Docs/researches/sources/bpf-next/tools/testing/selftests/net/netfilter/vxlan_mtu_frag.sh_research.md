# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/vxlan_mtu_frag.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/vxlan_mtu_frag.sh`
- Purpose: regression test for br_netfilter handling of oversized VXLAN traffic with VLAN-aware bridge/VNI mappings; success criterion is “no panic”.
- Important symbols/configuration: namespaces `host/vtep/router`; single VXLAN device `vxd` in `external vnifilter` mode; bridge `br0` with VLAN filtering; tests both untagged and VLAN-tagged pings after setting `vxd mtu 1000` and sending `-s2000`.
- Dependencies: `lib.sh`, `br_netfilter` module, `ip`, `bridge`, VXLAN support.
- Integration role: crash/regression coverage rather than dataplane correctness; it builds a minimal bridge/VXLAN/VLAN topology and emits oversized traffic that should be dropped safely.
- Risks: intentionally ignores ping failure and always returns success from inner test helpers; not a correctness oracle; only useful for catching kernel crashes/warnings.
- Study notes: good reference for compact VLAN-to-VNI bridge setup using `bridge vlan ... tunnel_info` and `bridge vni add`.
