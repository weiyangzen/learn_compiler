# Research: sources/bpf-next/tools/lib/list_sort.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/list_sort.c`
- Purpose: stable linked-list mergesort implementation copied from kernel list library.
- Important symbols: internal `merge()`, `merge_final()`, exported `list_sort()`.
- Dependencies: Linux intrusive list API and optional `EXPORT_SYMBOL`.
- Integration role: generic list sorting primitive used by tools code operating on `struct list_head`.
- Risks/study notes: algorithm intentionally converts list to null-terminated singly linked form during sorting, then restores `prev` links only in final merge; comparator may return boolean or tri-state but stability depends on `<= 0` semantics.
