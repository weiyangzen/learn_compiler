# Research: sources/bpf-next/arch/arm64/lib/memchr.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/memchr.S`
Optimized `memchr` using 8-byte parallel byte-match detection (`REP8_01`/`REP8_7f`) plus byte cleanup. It depends on endian-aware bit scanning (`CPU_LE(rev)`) and unaligned accesses, and exports a weak `memchr`. Study note: it is a compact example of the classic “subtract/OR/test high bits” vector-within-a-register trick.
