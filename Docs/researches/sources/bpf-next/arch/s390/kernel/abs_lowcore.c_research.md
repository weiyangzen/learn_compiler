# Research: sources/bpf-next/arch/s390/kernel/abs_lowcore.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/abs_lowcore.c`
- Manages mapping/unmapping of per-CPU lowcore pages into the absolute lowcore region via `abs_lowcore_map()` and `abs_lowcore_unmap()`.
- Depends on page-table helpers from `<linux/pgtable.h>` plus s390 lowcore/section symbols; integration role is bringing a CPU’s `struct lowcore` into the fixed absolute address window. The rollback path is careful to avoid sleeping unmaps when `alloc == false`, which signals atomic-context usage.
