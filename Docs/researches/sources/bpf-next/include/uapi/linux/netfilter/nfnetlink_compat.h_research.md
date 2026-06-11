# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_compat.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_compat.h`
Purpose: old userspace-only nfnetlink attribute helpers kept for compatibility. Important symbols: `struct nfattr`, `NFA_*` alignment/walking macros, legacy multicast masks; depends on `linux/types.h` and only exposes content outside `__KERNEL__`. Integration role: older libnetfilter/libiptc style parsers can still build and walk nfnetlink attribute payloads; risks/study notes: these macros predate generic `nlattr`, so mixing old/new attribute helpers can cause parsing mistakes.
