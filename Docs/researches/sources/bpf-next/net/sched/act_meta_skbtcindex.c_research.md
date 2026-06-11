# Research: sources/bpf-next/net/sched/act_meta_skbtcindex.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_meta_skbtcindex.c`
- Purpose: IFE metadata module for `skb->tc_index`, mapping the 16-bit classifier index into IFE metadata.
- Important symbols/deps: `ife_skbtcindex_ops` uses `IFE_META_TCINDEX`, `NLA_U16`, `ife_encode_meta_u16()`, `ife_check_meta_u16()`, `ife_get_meta_u16()`, `ife_alloc_meta_u16()`, `ife_validate_meta_u16()`, and generic release logic.
- Risks/study notes: encode reads `skb->tc_index` into a `u32` but serializes with the 16-bit helper, so truncation is intentional to the metadata ABI; decode uses `ntohs()`. Alias string is `"tcindex"` while `.name` is `"tc_index"`.
