# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_osf.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_osf.h`
Purpose: xt wrapper/alias layer around `nfnetlink_osf.h`. Important symbols: flag/log/TTL aliases and typedef-like macros to `nf_osf_*` types. Integration role: keeps xt OS fingerprint module ABI synced with generic OSF definitions; risks/study notes: actual payload semantics are defined in the included OSF header.
