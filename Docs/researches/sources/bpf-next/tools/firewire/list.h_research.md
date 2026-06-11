# Research: sources/bpf-next/tools/firewire/list.h

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/firewire/list.h`
- Purpose: tiny intrusive doubly linked-list helper used by the FireWire tools.
- Important symbols: `struct list`, `list_init()`, `list_append()`, `list_remove()`, `list_for_each_entry`.
- Dependencies/integration: local alternative to kernel list macros, used by transaction/subaction queues in `nosy-dump.c`.
- Risks/study notes: no safety checks; callers must maintain list invariants manually. Macro style depends on GNU `typeof`.
