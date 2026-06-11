# Research: sources/bpf-next/tools/lib/bpf/netlink.c

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/netlink.c`
- Purpose: netlink-based implementations for XDP link management/querying and TC qdisc/filter management.
- Important symbols/configuration: netlink open/send/receive helpers, `bpf_xdp_attach()`, `bpf_xdp_detach()`, `bpf_xdp_query()`, `bpf_xdp_query_id()`, `bpf_tc_hook_create()`, `bpf_tc_hook_destroy()`, `bpf_tc_attach()`, `bpf_tc_detach()`, `bpf_tc_query()`, plus internal metadata structs for XDP state.
- Dependencies: netlink sockets, rtnetlink/generic-netlink, `nlattr.h` request/attribute builders, Linux `if_link`/`pkt_cls`/`netdev` interfaces, public `bpf.h` info queries.
- Integration role: this is the userspace plumbing behind the public XDP/TC APIs from `libbpf.h`, translating option structs into netlink messages and parsing kernel replies.
- Risks: message parsing is sensitive to sequence/pid correctness and kernel attribute layouts. Feature queries for `netdev` generic netlink gracefully degrade when the family is absent. TC APIs enforce many argument combinations and reject unsupported attach modes.
- Study notes: the library uses the same `OPTS_VALID/GET/SET` pattern here as elsewhere. Netlink extended ACK parsing is integrated for better diagnostics, and XDP querying splits route-netlink attachment info from generic-netlink feature info.
