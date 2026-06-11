# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_mark_t.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_mark_t.h`
Purpose: bridge mark target payload. Important symbols: encoded `MARK_*_VALUE` action constants and `ebt_mark_t_info`. Integration role: reuses verdict integer bits to carry mark set/or/and/xor actions compatibly; risks/study notes: action encoding is intentionally bit-level ABI trickery.
