# Research: sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set_hash.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set_hash.h`
- Purpose: Hash-type-specific ipset error codes.
- Important symbols/deps: Adds `IPSET_ERR_HASH_FULL`, `IPSET_ERR_HASH_ELEM`, protocol/range-related hash errors; depends on `ip_set.h`.
- Integration/risk/study notes: Like the bitmap variant, this is mainly for error decoding in userland tooling.
