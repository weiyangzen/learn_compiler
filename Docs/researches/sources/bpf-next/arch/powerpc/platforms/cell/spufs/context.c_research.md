# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/context.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/context.c`
- Purpose: SPU context object allocation, teardown, refcounting, owner-MM tracking, and saved-state acquisition helpers.
- Important symbols: global `atomic_t nr_spu_contexts`; `alloc_spu_context()`; `destroy_spu_context()`; `spu_forget()`; `spu_unmap_mappings()`; `spu_acquire_saved()` / `spu_release_saved()`.
- Dependencies/config: depends on CSA setup/teardown (`spu_init_csa`, `spu_fini_csa`), scheduler helpers, and gang membership functions.
- Integration role: central object lifecycle for all `spufs` directory instances and scheduler state.
- Risks: ownership of `ctx->owner` mm is subtle; `spu_forget()` open-codes a saved-state acquire/deactivate sequence and assumes correct call timing during inode teardown; mapping invalidation spans several independently opened pseudo-files.
- Study notes: understand `SPU_STATE_SAVED` vs `SPU_STATE_RUNNABLE` here before reading most file operations.
