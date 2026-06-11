# Research: sources/bpf-next/kernel/bpf/net_namespace.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/net_namespace.c`
- Manages BPF program and link attachment to network namespaces, including per-net run arrays, query/attach/detach syscalls, and automatic cleanup on netns teardown.
- Key symbols: `struct bpf_netns_link`, global `netns_bpf_mutex`, direct attach/detach helpers, link ops (`bpf_netns_link_ops`), pernet init/pre-exit hooks, and `netns_bpf_prog_query()/attach()/detach()` / `netns_bpf_link_create()`.
- Risks/study notes: direct program attachment and link-based attachment are mutually exclusive per attach point; `pre_exit` nulls `net_link->net` instead of pinning `struct net`, enabling auto-detach; attach-type-specific static keys are incremented/decremented for some hooks (`NETNS_BPF_SK_LOOKUP`).
