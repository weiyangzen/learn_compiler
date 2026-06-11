# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/ctx_skb.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/ctx_skb.c`
- Purpose: large access-control test matrix for `struct __sk_buff` across multiple program types.
- Important symbols/config: covers readable/writable skb fields, socket-vs-tc-vs-sk_skb differences, direct packet read/write patterns, `cb[]` access granularity/alignment, special fields like `gso_segs`, `gso_size`, `hwtstamp`, `wire_len`, and pointer-comparison misuse cases.
- Dependencies/integration: depends on `offsetof(struct __sk_buff, ...)`, many program-type overrides, alignment flags, and packet-pointer semantics in SK_SKB/SCHED_CLS/CGROUP_SKB/etc.
- Risks: context accessibility is program-type dependent, so identical instructions can flip between ACCEPT/REJECT. Endianness-conditioned byte/halfword tests around `hash` are especially ABI-sensitive.
- Study notes: best read as a permission table for skb context fields plus packet-pointer proof patterns.
