# Research: sources/bpf-next/include/linux/rculist_nulls.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rculist_nulls.h`
RCU helpers for `hlist_nulls`, whose nulls markers encode bucket identity to support restartable lockless hash traversal. Important APIs are add/delete/replace helpers and the `hlist_nulls_for_each_entry_rcu*` macros with their explicit barrier note; risks are specialized nulls semantics, restart requirements under races, and the usual grace-period lifetime rules.
