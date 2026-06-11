# Research: sources/bpf-next/net/netfilter/nf_conntrack_seqadj.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_seqadj.c`
- Purpose: sequence/ack/SACK adjustment support for TCP payload mangling, typically used by helpers/NAT that change byte counts in-flight.
- Important symbols/config: `nf_ct_seqadj_init()`, `nf_ct_seqadj_set()`, `nf_ct_tcp_seqadj_set()`, `nf_ct_seq_adjust()`, `nf_ct_seq_offset()`, plus internal SACK adjustors.
- Dependencies/integration: depends on conntrack seqadj extension presence (`nfct_seqadj()`), conntrack lock for correction state, TCP checksum replacement helpers, and writable skb linear data.
- Risks/study notes: `nf_ct_seqadj_set()` warns if callers forgot the extension setup. Adjustment is TCP-only and mutates both header sequence fields and SACK blocks. This file is the shared byte-count correction backend called from `nf_confirm()` and OVS helper paths.
