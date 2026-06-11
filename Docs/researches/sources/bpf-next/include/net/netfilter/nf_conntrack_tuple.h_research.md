# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_tuple.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_tuple.h`
Purpose: canonical conntrack tuple representation and comparison helpers. Important symbols are `struct nf_conntrack_man`, `struct nf_conntrack_tuple`, mask structs, debug dump helpers, direction macro, tuple-hash entry, and equality/masked-compare helpers. Dependencies are netfilter tuple-common types and list-nulls; integration role is the key identity format for hash lookup, NAT manipulation, expectations, and netlink serialization. Risks/study notes: the tuple deliberately separates manipulable source and fixed destination portions for NAT; masked comparison only masks source fields and always requires exact destination match.
