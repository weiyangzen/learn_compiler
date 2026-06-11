# Research: sources/bpf-next/tools/perf/util/intlist.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/intlist.c`
Implements an ordered integer set/map on top of perf’s generic `rblist`. `struct int_node` stores the integer key and a `priv` pointer; callbacks provide node allocation, deletion, and key comparison, while helpers cover add/remove/find/findnew/entry parsing. Dependencies are minimal: `rblist`, Linux RB-tree/container macros, and libc allocation/parsing. Integration role is as a reusable utility for storing sorted unique integer IDs or filters. Risks: list parsing accepts `strtol` results directly into `unsigned long`, so malformed negatives or overflow behavior depends on libc/implicit conversion; otherwise logic is straightforward.
