# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_among.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_among.h`
Purpose: match ABI for MAC/(optional IP) set membership using wormhash tables. Important symbols: tuple/hash structs, size/accessor macros, `ebt_among_info`, negate flags. Integration role: embeds read-mostly hash tables directly in rule blobs for bridge matching; risks/study notes: offset-based self-relative layout is easy to parse incorrectly if struct packing changes.
