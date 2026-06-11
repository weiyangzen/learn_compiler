# Research: sources/bpf-next/arch/powerpc/sysdev/msi_bitmap.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/msi_bitmap.c`
- Purpose: generic hardware-IRQ bitmap allocator used by MPIC MSI code and similar consumers.
- Key symbols/config: aligned allocator/free/reserve helpers, DT range handling via `msi_bitmap_reserve_dt_hwirqs()`, slab-vs-memblock allocation in `msi_bitmap_alloc()`, and optional built-in selftests.
- Dependencies/integration/risks: depends on kernel bitmap helpers, OF, and early-boot memblock; an important study point is that DT range reservation first marks the whole bitmap reserved and then releases allowed ranges.
