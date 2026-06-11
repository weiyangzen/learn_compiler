# Research: sources/bpf-next/tools/testing/selftests/net/skf_net_off.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/skf_net_off.c`
- Purpose: exercises classic socket filter access to `SKF_NET_OFF` on IPv6 UDP packets arriving via TAP/TUN, with optional fragmented NAPI path.
- Important symbols/configuration: `tun_open()` enables `IFF_TAP` and optionally `IFF_NAPI|IFF_NAPI_FRAGS`; `sk_set_filter()` attaches a classic BPF program that checks packet type, IPv6 next-header, and UDP destination port using `SKF_AD_OFF` and `SKF_NET_OFF`; `tun_write()` crafts Ethernet+IPv6+UDP+payload manually; `raw_read()` verifies the raw socket receives exactly one payload word.
- Dependencies/integration: depends on `/dev/net/tun`, classic BPF socket filter ABI, raw IPv6 UDP sockets, and prior TAP configuration; driven by `skf_net_off.sh`.
- Risks/study notes: tightly coupled to linearization/early-demux behavior and exact skb layout assumptions; the test comments explicitly call out required GRO and `ip_early_demux` settings, which are part of the test contract.
