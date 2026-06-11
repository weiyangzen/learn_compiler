# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_symmetric_ipv6.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_symmetric_ipv6.sh`
Purpose: IPv6 transport/payload version of the symmetric VXLAN L2VNI/L3VNI test.

Important symbols/configuration: Mirrors the IPv4 symmetric script with IPv6 underlay VTEPs and IPv6 host/gateway addressing. `vx10` and `vx20` use VNIs 1010/1020; `vx4001` carries the L3 VNI. `l3_vni_init` installs `/128` host routes in `vrf-green` through `vlan4001`. `setup_prepare` enables forwarding inside `ns1`.

Dependencies: `lib.sh`, IPv6-capable `ip`/`bridge` operations.

Integration role: Confirms symmetric routed VXLAN behavior over IPv6 with explicit L2/L3 VNI separation.

Risks: As in the IPv4 version, most state is static and preinstalled; this is not exercising discovery/learning. The switch-side port VLAN assignments are added later in `switch_create`, so ordering matters.

Study notes: Compare with `vxlan_asymmetric_ipv6.sh` to understand the architectural difference between local SVI routing and routed overlay VNI forwarding.
