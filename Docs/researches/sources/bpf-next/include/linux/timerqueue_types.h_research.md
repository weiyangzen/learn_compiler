# Research: sources/bpf-next/include/linux/timerqueue_types.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/timerqueue_types.h`
- Purpose: bare type definitions for timerqueue nodes and heads.
- Important symbols: `struct timerqueue_node`, `timerqueue_head`, `timerqueue_linked_node`, `timerqueue_linked_head`.
- Dependencies: rbtree types and `ktime_t`.
- Integration role: minimal include for code that stores timerqueue objects or embeds them in other structs.
- Risks/study notes: like `timer_types.h`, semantics live elsewhere; `expires` is the sort key and must stay consistent with queue operations.
