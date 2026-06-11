# Research: sources/bpf-next/net/ipv6/ping.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/ping.c`
- Purpose: IPv6 ping socket implementation (`SOCK_DGRAM`, `IPPROTO_ICMPV6`) plus procfs exposure.
- Important symbols/config: `ping_v6_sendmsg()` is the main transmit path; `pingv6_prot` defines the protocol operations; `pingv6_protosw` registers it with the inet6 stack.
- Integration role: validates/preprocesses destination and scope rules, parses ancillary IPv6 tx control data, does route lookup with `ip6_sk_dst_lookup_flow()`, builds a fake ICMPv6 header context (`pingfakehdr`), and sends through `ip6_append_data()` followed by `icmpv6_push_pending_frames()`.
- Dependencies: generic ping helpers, IPv6 datagram routing/options helpers, BPF cgroup connect hook in `ping_v6_pre_connect()`, optional procfs per-net registration.
- Risks/study notes: control-message parsing is explicitly incomplete for changing txoptions/flow info; parsed options are dropped after validation. The module installs real IPv6 callback pointers into `pingv6_ops` at init and swaps them back to dummy stubs on exit.
