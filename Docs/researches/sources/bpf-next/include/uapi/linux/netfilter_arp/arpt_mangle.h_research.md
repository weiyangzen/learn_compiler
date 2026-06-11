# Research: sources/bpf-next/include/uapi/linux/netfilter_arp/arpt_mangle.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_arp/arpt_mangle.h`
Purpose: target payload for ARP packet mangling. Important symbols: `struct arpt_mangle`, `ARPT_MANGLE_*` field flags, `ARPT_MANGLE_MASK`. Integration role: rewrites ARP sender/target MAC/IP fields and returns a standard verdict; risks/study notes: `target` stores ebtables-like verdict integer semantics.
