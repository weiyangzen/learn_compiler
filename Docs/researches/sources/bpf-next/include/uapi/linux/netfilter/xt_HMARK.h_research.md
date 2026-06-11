# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_HMARK.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_HMARK.h`
Purpose: target payload for hashed mark assignment. Important symbols: flag enum (`XT_HMARK_*`), `union hmark_ports`, `struct xt_hmark_info` with addr/port masks, hash seed, modulus, offset; depends on `union nf_inet_addr`. Integration role: deterministic mark generation from flow keys for load spreading or policy routing; risks/study notes: packed bit meaning comes from `flags`, so incorrect combinations change hashing semantics.
