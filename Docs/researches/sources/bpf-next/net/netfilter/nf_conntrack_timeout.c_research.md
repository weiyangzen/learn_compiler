# Research: sources/bpf-next/net/netfilter/nf_conntrack_timeout.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_timeout.c`
- Purpose: conntrack timeout-policy attachment and detachment glue for named timeout objects managed by an external timeout subsystem.
- Important symbols/config: exported hook pointer `nf_ct_timeout_hook`, `nf_ct_untimeout()`, `nf_ct_set_timeout()`, `nf_ct_destroy_timeout()`.
- Dependencies/integration: requires a provider behind `nf_ct_timeout_hook` to resolve names and drop references. Uses conntrack timeout extension storage and cleanup iteration across a netns.
- Risks/study notes: `nf_ct_set_timeout()` hard-checks both L3 and L4 protocol match before attaching a policy. If the timeout hook base is absent, calls fail with `-ENOENT`. `nf_ct_untimeout()` only clears attached timeout pointers; it does not destroy conntracks.
