# Research: sources/bpf-next/include/trace/events/net.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/net.h`
- Purpose: broad network device datapath tracing for TX start/result/timeout, RX queue/receive entry/exit, and verbose skb metadata at ingress.
- Important symbols: `net_dev_start_xmit`, `net_dev_xmit`, `net_dev_xmit_timeout`, shared template events for queue/RX, and verbose RX templates that record VLAN, hash, GSO, NAPI, and header offsets.
- Dependencies/integration: depends on skb/netdevice internals, optional busy-poll NAPI ids, and per-netns `net_cookie`.
- Risk/study note: this is skb-struct observability, not protocol decoding; high-cardinality pointer and size fields make it powerful for performance debugging but noisy.
