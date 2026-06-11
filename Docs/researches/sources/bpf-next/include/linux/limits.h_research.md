# Research: sources/bpf-next/include/linux/limits.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/limits.h`
Kernel numeric limits header layering UAPI limits, kernel types, and VDSO limits, then defining max/min constants for `size_t`, `phys_addr_t`, `resource_size_t`, and basic integer types. It is a core utility header with no runtime logic.

Study note: `U32_MIN` is explicitly `0`, while signed mins derive from max values; this is simple but widely foundational.
