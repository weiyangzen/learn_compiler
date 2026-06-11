# Research: sources/bpf-next/include/linux/rculist_bl.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rculist_bl.h`
RCU helpers for `hlist_bl`, where a lock bit is stored in the low pointer bits. Important symbols are the first/next accessors, `hlist_bl_set_first_rcu()`, add/delete helpers, and traversal macros; the main risk is low-bit pointer encoding, which makes alignment and locking discipline non-optional.
