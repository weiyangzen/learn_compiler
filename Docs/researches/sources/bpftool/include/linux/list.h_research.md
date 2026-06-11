# Research: sources/bpftool/include/linux/list.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/include/linux/list.h`
A compact intrusive doubly-linked-list implementation mirroring core kernel list APIs: init, add/add_tail, delete, emptiness tests, entry conversion, and common iteration macros including safe iteration. It depends on `linux/types.h` and `container_of`.

Integration role is enabling kernel-style list manipulation in userspace parts of bpftool. Risk/study note: unlike the full kernel header, this subset is small and assumes callers obey list invariants; misuse yields poisoned pointers on delete.
