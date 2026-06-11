# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_tcp.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_tcp.h`
- Purpose: internal TCP conntrack state representation.
- Key symbols: `ip_ct_tcp_state` sequence/window tracker fields, `ip_ct_tcp` with per-direction `seen[2]`, FSM state, retransmission and last-packet cache.
- Dependencies/integration: imports public `tcp_conntrack` enum from uapi; used by conntrack TCP validator/FSM.
- Risks/study notes: this is heavily sequence-number sensitive; fields like `td_end`, `td_maxend`, `last_seq`, `last_ack` are the core anti-desync state.
