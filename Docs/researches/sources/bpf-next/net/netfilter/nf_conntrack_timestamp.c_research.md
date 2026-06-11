# Research: sources/bpf-next/net/netfilter/nf_conntrack_timestamp.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_timestamp.c`
- Purpose: seeds per-net conntrack timestamping default from a module parameter.
- Important symbols/config: module parameter `tstamp` backed by `nf_ct_tstamp`, and `nf_conntrack_tstamp_pernet_init()`.
- Dependencies/integration: writes `net->ct.sysctl_tstamp`; actual timestamp extension use/allocation is elsewhere.
- Risks/study notes: this is configuration-only glue. The important thing to study is how this default interacts with the standalone sysctl path, not the code here.
