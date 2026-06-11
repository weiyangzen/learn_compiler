# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_recent.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_recent.h`
Purpose: recent-list match ABI. Important symbols: flag bits for check/set/update/remove/TTL/reap, name length, two struct revisions adding `mask`. Integration role: stateful list-based rate/recency policies keyed by source or destination; risks/study notes: meaning of `check_set` is bitwise and version 1 changes keying with subnet masks.
