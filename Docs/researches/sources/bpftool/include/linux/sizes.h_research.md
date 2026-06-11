# Research: sources/bpftool/include/linux/sizes.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/include/linux/sizes.h`
Defines only `SZ_32K`. It is a trimmed compatibility header for userspace builds that need a kernel-style size constant without importing the full kernel header set.

Study note: if additional size macros are used elsewhere, they must come from other local headers or will require extension here.
