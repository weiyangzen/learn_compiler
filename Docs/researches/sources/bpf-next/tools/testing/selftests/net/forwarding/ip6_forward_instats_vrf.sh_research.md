# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6_forward_instats_vrf.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6_forward_instats_vrf.sh`
Validates IPv6 input error/discard accounting on the ingress router interface while forwarding through a VRF-backed router, checking `Ip6InTooBigErrors`, `Ip6InHdrErrors`, `Ip6InAddrErrors`, and `Ip6InDiscards`. It uses MTU manipulation, traceroute, temporary forwarding disable, and an XFRM block policy; the study point is per-interface IPv6 stats behavior under forwarding-path failures, not forwarding correctness itself.
