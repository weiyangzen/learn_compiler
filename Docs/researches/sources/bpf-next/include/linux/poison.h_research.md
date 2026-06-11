# Research: sources/bpf-next/include/linux/poison.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/poison.h`
Centralizes poison values used across kernel subsystems to catch use-after-free, uninitialized list entries, redzones, and debug sentinel states. Important definitions include `LIST_POISON*`, `PAGE_POISON`, `POISON_FREE`, `BPF_PTR_POISON`, `VFS_PTR_POISON`, etc., optionally offset by `CONFIG_ILLEGAL_POINTER_VALUE`. Integration role is diagnostic: many allocators and container subsystems use these constants to make bugs fail loudly. Study notes: these are ABI-internal debug contracts only, and some values are consumed with extra embedded bits (`PP_SIGNATURE`), so they are not arbitrary interchangeable sentinels.
