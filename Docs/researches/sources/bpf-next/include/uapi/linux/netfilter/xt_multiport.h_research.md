# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_multiport.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_multiport.h`
Purpose: match payload for many-port comparisons. Important symbols: direction enum, `XT_MULTI_PORTS`, old and v1 structs with per-port flags and invert. Integration role: encodes up to 15 ports or port-ranges compactly; risks/study notes: v1 adds `pflags` meaning, so old blobs cannot express ranges the same way.
