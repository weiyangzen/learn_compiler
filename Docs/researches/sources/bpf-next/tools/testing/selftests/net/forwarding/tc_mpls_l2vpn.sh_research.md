# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_mpls_l2vpn.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_mpls_l2vpn.sh`
Purpose: tests L2VPN-style Ethernet-over-MPLS forwarding built purely from tc actions.

Important symbols/configuration: on ingress of edge ports, traffic gets `mpls mac_push`, then `vlan push_eth` to synthesize an outer Ethernet header, then `mirred` to the MPLS port; MPLS ingress does the inverse with `vlan pop_eth` and `mpls pop protocol teb`. Labels 101 and 102 distinguish the two LER directions.

Dependencies: `lib.sh`, tc action support for MPLS and Ethernet header push/pop.

Integration role: demonstrates tc as a programmable pseudowire datapath without involving IP routing or dedicated tunnel devices.

Risks/study notes: both plain IPv4 and IPv6 pings are used, but the transport is L2 pseudowire; offload rerun is attempted after baseline, so differences here can expose hardware action-pipeline gaps.
