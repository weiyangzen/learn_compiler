# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_NFQUEUE.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_NFQUEUE.h`
Purpose: target payloads for steering packets into NFQUEUE. Important symbols: `xt_NFQ_info` through `_v3`, queue count, bypass/fanout flags. Integration role: rules direct packets to one or more queue numbers with versioned semantics; risks/study notes: revisions changed field meaning from bare `bypass` to bitmask flags.
