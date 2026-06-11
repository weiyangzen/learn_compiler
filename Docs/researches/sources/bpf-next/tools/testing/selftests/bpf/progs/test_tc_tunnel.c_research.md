# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_tunnel.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_tunnel.c`
- Purpose/integration: large TC tunnel encapsulation/decapsulation matrix covering IPv4/IPv6 outer headers, GRE/UDP/IPIP/VXLAN/MPLS/ETH payload modes, and room adjustment flags.
- Key symbols/deps/risks: core helpers `__encap_ipv4`, `__encap_ipv6`, `encap_ipv6_ipip6`, `decap_internal`, many `SEC("tc")` entry points for each variant, and constants like `VXLAN_UDP_PORT`, `ETH_P_TEB`, `mpls_label`. It is rich in header synthesis and `bpf_skb_adjust_room()` flag combinations; visible risks are narrow parser assumptions and, in `ERSPAN_V1` blocks, apparent use of `index` without local declaration if that branch is enabled.
