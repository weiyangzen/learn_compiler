# Research: sources/bpf-next/net/netfilter/nf_conntrack_sane.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_sane.c`
- Purpose: SANE helper that watches the scanner control channel for `SANE_NET_START` and creates an expected TCP connection to the returned data port.
- Important symbols/config: module `ports[]`, local wire structs `sane_request` and `sane_reply_net_start`, helper `help()`, expectation policy `sane_exp_policy`, helper array `sane[]`.
- Dependencies/integration: uses helper private state `struct nf_ct_sane_master`, TCP payload parsing via `skb_header_pointer()`, and standard expectation APIs. Registered for both IPv4 and IPv6 TCP listeners.
- Risks/study notes: logic only triggers once the control connection is established in both directions and only for exact-size request/reply frames. The helper treats malformed or unsuccessful replies as ignorable, but expectation allocation/addition failure can drop the packet.
