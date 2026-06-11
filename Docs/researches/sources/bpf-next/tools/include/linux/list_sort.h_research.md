# Research: sources/bpf-next/tools/include/linux/list_sort.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/list_sort.h`
Purpose: declaration surface for linked-list sorting. Important symbols: `list_cmp_func_t` and `list_sort(void *priv, struct list_head *head, list_cmp_func_t cmp)`. Dependencies/integration: depends on `linux/types.h`; implementation is elsewhere. Risk/study note: ABI surface is just the comparator signature and external function declaration.
