# Research: sources/bpf-next/include/linux/list_sort.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/list_sort.h`
- Purpose: public declaration for linked-list sorting.
- Important symbols: `list_cmp_func_t` comparator type and `list_sort(void *priv, struct list_head *head, list_cmp_func_t cmp)`.
- Dependencies/integration: only forward-declares `struct list_head`; implementation lives elsewhere and will reorder the intrusive list in place.
- Risks/study notes: comparator is marked `nonnull(2,3)` and receives opaque `priv`; callers must ensure comparator defines a stable ordering for list elements.
