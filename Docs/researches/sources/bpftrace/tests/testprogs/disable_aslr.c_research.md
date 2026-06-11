# Research: sources/bpftrace/tests/testprogs/disable_aslr.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/disable_aslr.c`
Purpose: wrapper that disables ASLR via `personality(ADDR_NO_RANDOMIZE)` then `execv()`s another program. Integration role: supports deterministic address-based uprobe/watchpoint tests. Risk: depends on kernel honoring personality flags.
