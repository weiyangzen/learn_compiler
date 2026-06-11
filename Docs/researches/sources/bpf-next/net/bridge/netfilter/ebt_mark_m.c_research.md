# Research: sources/bpf-next/net/bridge/netfilter/ebt_mark_m.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_mark_m.c`
Purpose: ebtables match on `skb->mark` with exact masked compare or “any masked bit set” semantics plus inversion.

Important symbols/configuration: `ebt_mark_mt()` implements either equality-on-mask or OR-style test depending on `EBT_MARK_OR`; `ebt_mark_mt_check()` ensures exactly one supported mode is selected and bitmask is non-empty.

Dependencies and integration: xtables match `"mark_m"` with optional compat conversion structs for 32-bit userspace.

Risks: the dual semantics (`OR` vs masked equality) are compact but easy to misread in userspace tooling; invalid bitmask combinations are rejected early.

Study notes: pair this with `ebt_mark.c`; together they provide mark mutation and mark filtering in the legacy bridge path.
