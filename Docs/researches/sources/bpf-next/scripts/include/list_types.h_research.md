# Research: sources/bpf-next/scripts/include/list_types.h

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/include/list_types.h`
Purpose: type-only declarations for intrusive list nodes: `struct list_head`, `struct hlist_head`, and `struct hlist_node`. It has no behavior, only the ABI/layout foundation consumed by `list.h` and higher-level Kconfig structures like `struct symbol`, `struct expr`, and `struct menu`. Integration role: central shared node definitions avoid circular inclusion. Study note: because these are embedded nodes, object lifetime and membership state are managed entirely by callers.
