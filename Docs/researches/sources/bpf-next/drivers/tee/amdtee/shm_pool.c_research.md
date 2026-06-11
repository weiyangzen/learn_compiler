# Research: sources/bpf-next/drivers/tee/amdtee/shm_pool.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/amdtee/shm_pool.c`
- Purpose: implements a simple page-based `tee_shm_pool` for AMDTEE.
- Important symbols/config: `pool_op_alloc()` allocates zeroed pages, sets `kaddr/paddr/size`, then maps them into TEE; `pool_op_free()` unmaps and frees pages; `amdtee_config_shm()` returns a pool wired to these ops.
- Dependencies: generic TEE shared-memory pool API and AMDTEE SHM map/unmap helpers.
- Integration role: provides the backend allocator used by the TEE device for kernel/client shared memory.
- Risks: allocation ignores requested alignment beyond page alignment; map failure requires immediate local free and nulling of `shm->kaddr`.
- Study notes: intentionally minimal; all interesting policy is in the map/unmap callbacks rather than the allocator itself.
