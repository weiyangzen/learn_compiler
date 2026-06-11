# Research: sources/bpf-next/include/net/dropreason-core.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dropreason-core.h`
Purpose: canonical core enumeration of skb drop reasons. Important symbols: `DEFINE_DROP_REASON()` macro list, the documented `enum skb_drop_reason`, subsystem-mask constants, and convenience macros `SKB_DR*`. Dependencies/integration: used by `kfree_skb_reason()`, tracing, stats, and extended subsystem-specific drop-reason schemes. Risks/study notes: enum ordering is effectively part of tooling/tracing expectations; `*_MAX` values are sentinels, not real reasons; the upper 16 bits are reserved for subsystem tagging.
