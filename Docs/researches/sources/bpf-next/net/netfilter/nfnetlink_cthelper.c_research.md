# Research: sources/bpf-next/net/netfilter/nfnetlink_cthelper.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nfnetlink_cthelper.c`
Userspace-managed conntrack helper registration and introspection. It parses tuple/policy/config attributes, creates `struct nf_conntrack_helper` wrappers in `struct nfnl_cthelper`, routes matching traffic to userspace queues via `nfnl_userspace_cthelper()`, and supports update/dump/delete flows over `NFNL_SUBSYS_CTHELPER`. Dependencies include conntrack helper/expect/ecache APIs and CAP_NET_ADMIN gating; risks/study notes: policy parsing is strict about class counts and names, helper private data length is bounded by `struct nf_conn_help::data`, and deletion refuses active helpers via refcount checks.
