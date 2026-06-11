# Research: sources/bpf-next/net/netfilter/nf_conntrack_proto_tcp.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_tcp.c`
- Purpose: main TCP conntrack engine: state machine, window/sequence validation, option parsing, retransmit heuristics, timeout selection, and netlink serialization.
- Important symbols/config: state tables `tcp_conntracks`, helpers `tcp_options()`, `tcp_sack()`, `tcp_in_window()`, `tcp_new()`, `nf_conntrack_tcp_packet()`, `nf_conntrack_tcp_set_closing()`. Per-net knobs: `tcp_loose`, `tcp_be_liberal`, `tcp_ignore_invalid_rst`, `tcp_max_retrans`, plus timeout arrays.
- Dependencies/integration: tightly integrated with seq-adjust (`nf_ct_seq_offset()`), NATed sequence accounting, event cache, optional synproxy handling, and per-net sysctl-backed defaults. Exported as `nf_conntrack_l4proto_tcp`.
- Risks/study notes: the ignored/invalid/accept split is core to understanding behavior; some packets intentionally pass while only annotating state for later resynchronization. Midstream pickup with `tcp_loose=1` is explicitly supported. RFC5961 challenge-ACK handling, simultaneous open, and timeout shortening for suspect FIN/RST traffic are major study points.
