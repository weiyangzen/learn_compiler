# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_timeout.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_timeout.h`
Purpose: timeout-object support for assigning named protocol timeout policies to conntracks. Important symbols are `struct nf_ct_timeout`, `struct nf_conn_timeout`, lookup/add/data helpers, `nf_ct_set_timeout()`, `nf_ct_destroy_timeout()`, and optional hook table `nf_ct_timeout_hooks`. Dependencies are netns, conntrack core/common/extend, refcounting, and L4proto descriptors; integration role is per-flow override of protocol timeout tables, typically from netlink/userspace policy. Risks/study notes: timeout data is opaque variable-length payload owned by the L4 proto; most functionality is stubbed out unless `CONFIG_NF_CONNTRACK_TIMEOUT`.
