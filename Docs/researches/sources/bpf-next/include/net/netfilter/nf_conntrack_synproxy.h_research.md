# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_synproxy.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_synproxy.h`
Purpose: SYNPROXY-specific conntrack extension definitions. Important symbols are `struct nf_conn_synproxy`, lookup/add helpers, and `nf_ct_add_synproxy()` which also ensures seqadj state is present. Dependencies are seqadj, netns generic, and conntrack extensions; integration role is small feature glue for tracking proxy-generated initial sequence/timestamp offsets. Risks/study notes: the helper silently no-ops when SYNPROXY is not enabled; when enabled it couples SYNPROXY and seqadj extensions.
