# Research: sources/bpf-next/net/netfilter/nf_conntrack_acct.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_acct.c`
- Purpose: minimal accounting toggle plumbing; seeds per-netns conntrack accounting setting from a global module parameter.
- Important symbols/configuration: global `nf_ct_acct` module param `acct`; `nf_conntrack_acct_pernet_init()` copies it into `net->ct.sysctl_acct`.
- Dependencies/integration/risk/study notes: this file is small because actual counter updates live elsewhere (`nf_ct_acct_add`, extensions). Risk surface is low; main study note is that per-net defaults are snapshotted at netns init, not dynamically tied back to the module parameter.
