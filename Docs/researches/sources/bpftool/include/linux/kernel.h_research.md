# Research: sources/bpftool/include/linux/kernel.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/include/linux/kernel.h`
Provides a compact set of kernel utility macros for userspace: `container_of`, `max`, `roundup`, `ARRAY_SIZE`, and `round_up`. It depends on `build_bug.h` for array misuse detection.

Integration role is common macro infrastructure for bpftool code and companion headers. Risk/study note: macros rely heavily on GNU `typeof` extensions and expression semantics.
