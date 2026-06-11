# Research: sources/bpf-next/drivers/tee/tee_shm_pool.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/tee_shm_pool.c`
- Purpose: generic reserved-memory-backed `tee_shm_pool` using `gen_pool`.
- Important symbols: `pool_op_gen_alloc()/free()/destroy_pool()`, `tee_shm_pool_alloc_res_mem()`.
- Dependencies/integration: used by TEE drivers that have a pre-reserved physically contiguous shared-memory area; integrates with generic `tee_shm` allocation helpers via `struct tee_shm_pool_ops`.
- Risks/study notes: allocation rounds size up to the chosen alignment/min alloc order and clears `TEE_SHM_DYNAMIC`, so callers must trust `shm->size`, not the original request; reserved region must be page-aligned in both virtual and physical address space.
