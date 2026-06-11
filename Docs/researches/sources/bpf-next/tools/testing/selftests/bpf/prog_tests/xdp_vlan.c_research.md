# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_vlan.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_vlan.c`
- Purpose: validates VLAN tag manipulation by XDP plus TC in a two-namespace veth topology.
- Important symbols/config: `setup_network()` creates per-thread netns names, disables RX/TX VLAN offload on both ends, configures NS2 with a VLAN subinterface, and confirms ping initially fails; `xdp_vlan()` attaches an XDP program on NS1 ingress and a TC egress program to restore/push tags, then confirms bidirectional reachability.
- Dependencies/integration: uses `test_xdp_vlan.skel.h`, namespace helpers, XDP attach APIs, and TC clsact APIs.
- Risks/study notes: offload disabling is essential because the test requires the VLAN header to remain in packet payload. Two variants are covered: changing VLAN ID to 0 and fully removing the outer VLAN header.
