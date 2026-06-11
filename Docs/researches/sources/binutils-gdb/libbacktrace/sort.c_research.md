# Research: sources/binutils-gdb/libbacktrace/sort.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/sort.c`
- Purpose: custom in-place sort used to avoid allocator use in contexts like signal handlers.
- Important symbols: `swap`, `backtrace_qsort`.
- Key behavior: quicksort-style partitioning around the middle element, with tail-recursion elimination by always recursing into the smaller partition.
- Dependencies: only callback comparator and raw byte swapping.
- Integration role: shared utility for sorting symbol tables and other lookup structures in object-format readers.
- Risks: not stable; worst-case quicksort behavior is still possible; bytewise swap can be expensive for large elements.
- Study notes: the “recurse smaller, iterate larger” pattern is the key stack-depth safeguard.
