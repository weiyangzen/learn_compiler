# Research: sources/bpf-next/drivers/tee/tee_shm.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/tee_shm.c`
- Purpose: central shared-memory implementation for the TEE subsystem, covering pool-backed buffers, registered userspace/kernel buffers, DMA memory, DMA-BUF registration, fd export, mmap, and refcounted lifetime.
- Important symbols: `tee_shm_alloc_user_buf()`, `tee_shm_alloc_kernel_buf()`, `tee_shm_alloc_priv_buf()`, `tee_shm_alloc_dma_mem()`, `tee_shm_register_user_buf()`, `tee_shm_register_kernel_buf()`, `tee_shm_register_fd()`, `tee_dyn_shm_alloc_helper()/free_helper()`, `tee_shm_get_from_id()`, `tee_shm_put()`.
- Dependencies/integration: relies on `tee_device` IDR and mutex for handle tracking, pool ops for actual allocation/registration, anon inode fds for userspace handles, and optional DMA-heap integration through `tee_heap_update_from_dma_buf()`.
- Risks/study notes: multiple SHM modes (`POOL`, `DYNAMIC`, `DMA_BUF`, `DMA_MEM`, `USER_MAPPED`, `PRIV`) share one release path, so flag correctness is critical; `tee_shm_put()` removes IDR entries before final release to avoid refcount resurrection; mmap deliberately rejects user-registered and DMA-BUF-backed SHM.
