# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/gang.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/gang.c`
- Purpose: reference-counted gang container for grouping contexts and supporting affinity relationships.
- Important symbols: `alloc_spu_gang()`, `destroy_spu_gang()`, `spu_gang_add_ctx()`, `spu_gang_remove_ctx()`.
- Dependencies/config: uses `kref`, mutexes, and list management; actual affinity scheduling logic lives in `sched.c`.
- Integration role: lightweight ownership/list layer used by `inode.c` during gang/context creation and by scheduler affinity handling.
- Risks: `destroy_spu_gang()` only warns on leaked contexts; `spu_gang_remove_ctx()` mutates affinity flags when removing a context, so ordering matters.
- Study notes: this file is simple; pair it with the richer gang/affinity fields in `spufs.h` and the affinity scheduler code in `sched.c`.
