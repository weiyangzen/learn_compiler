# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_osf.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_osf.h`
Purpose: OS fingerprinting netlink/data structures shared with xtables/nft OSF code. Important symbols: fingerprint structs (`nf_osf_user_finger`, `nf_osf_nlmsg`), option/window enums, match flags/log levels/TTL modes; depends on IP/TCP header structs. Integration role: represents learned fingerprints and OSF control messages; risks/study notes: embedded protocol headers and option arrays make layout/endianness important.
