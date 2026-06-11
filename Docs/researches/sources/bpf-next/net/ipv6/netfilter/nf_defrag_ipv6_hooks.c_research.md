# Research: sources/bpf-next/net/ipv6/netfilter/nf_defrag_ipv6_hooks.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/nf_defrag_ipv6_hooks.c`
- Purpose: netfilter-facing IPv6 defragmentation hook module. It turns the conntrack reassembly engine into actual netfilter hooks on `PRE_ROUTING` and `LOCAL_OUT`.
- Important symbols/config: `ipv6_defrag_ops[]` registers `ipv6_defrag()` at `NF_IP6_PRI_CONNTRACK_DEFRAG`. `defrag6_mutex` serializes per-net enable/disable reference counting in `net->nf.defrag_ipv6_users`.
- Integration role: `ipv6_defrag()` skips packets already associated with real conntrack entries or marked `IP_CT_UNTRACKED`, then calls `nf_ct_frag6_gather()`. `-EINPROGRESS` becomes `NF_STOLEN`; success is `NF_ACCEPT`; errors are dropped.
- Dependencies: conntrack presence checks, bridge netfilter routing (`nf_bridge_in_prerouting`), exported enable/disable hook pointer `nf_defrag_v6_hook`.
- Risks/study notes: defrag users are refcounted per netns, with overflow protection. The defrag “user” passed to reassembly includes zone-based offsets, so conntrack zone handling is part of queue separation.
