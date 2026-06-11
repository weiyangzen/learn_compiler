# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_seqadj.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_seqadj.h`
Purpose: sequence-number adjustment extension for TCP payload mangling/NAT-like cases. Important symbols are `struct nf_ct_seqadj`, `struct nf_conn_seqadj`, lookup/add helpers, init/set/update APIs, and offset query helper. Dependencies are conntrack extensions and conntrack direction enums; integration role is storing and applying per-direction TCP sequence deltas. Study note: all adjustment state is per direction and keyed by correction position.
