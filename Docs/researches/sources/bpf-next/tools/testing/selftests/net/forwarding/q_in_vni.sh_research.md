# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/q_in_vni.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/q_in_vni.sh`
Purpose: complex Q-in-VNI selftest that combines 802.1ad bridging, VxLAN, remote namespaces, and per-tenant inner VLAN subinterfaces, currently only exercising IPv4 reachability; important symbols/config are `VXPORT`, `switch_create()` with `vx100`, `bridge fdb append ... dst ...`, `ns_init_common()`, and the nested `w2.{10,20}` remote host layout; it depends on `lib.sh` for VRFs, VLANs, VxLAN-adjacent commands, namespace execution, and forwarding enablement; study note: the default `ALL_TESTS` only includes `ping_ipv4`, so this file is mostly topology scaffolding for a larger potential suite.
