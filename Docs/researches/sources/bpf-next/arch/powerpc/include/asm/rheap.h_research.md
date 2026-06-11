# Research: sources/bpf-next/arch/powerpc/include/asm/rheap.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/rheap.h`
- Declares a “remote heap” allocator API for managing address ranges rather than normal kernel memory objects.
- Core data structures are `rh_block_t`, `rh_info_t`, and `rh_stats_t`; operations include lifecycle (`rh_create`, `rh_destroy`, `rh_init`), region management (`rh_attach_region`, `rh_detach_region`), allocation/free (`rh_alloc[_align|_fixed]`, `rh_free`), ownership tracking, and stats/dump helpers.
- Dependencies are minimal: `linux/list.h` for internal freelist/taken-list bookkeeping. Integration is through implementation elsewhere that manages hardware-visible or remote memory windows.
- Risks/study notes: sizes are `int` while addresses are `unsigned long`, so large-range arithmetic is a likely audit point; the interface exposes internal owner strings and block arrays, implying callers must respect allocator lifetime and static/dynamic flag contracts (`RHIF_STATIC_*`).
