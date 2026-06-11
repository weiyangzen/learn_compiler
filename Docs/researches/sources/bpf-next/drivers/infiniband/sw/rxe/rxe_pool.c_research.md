# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_pool.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_pool.c`
- Purpose: Generic indexed object-pool and lifetime management for RXE core objects.
- Important symbols: `rxe_type_info[]` defines per-object size/index ranges/cleanup hooks; `rxe_pool_init()` prepares an xarray-backed pool; `__rxe_add_to_pool()` allocates indices and initializes krefs; `__rxe_cleanup()` erases from lookup space, drops refs, waits for completion, and runs type cleanup; `__rxe_finalize()` publishes finalized objects into the xarray.
- Dependencies/config: Uses `xarray`, `kref`, completions, and cleanup hooks from other RXE modules (`rxe_qp_cleanup`, `rxe_mr_cleanup`, etc.).
- Integration role: This is the shared object registry behind QP/CQ/MR/AH/SRQ allocation, lookup by index/rkey-like spaces, and destruction ordering.
- Risks/study notes: Two-phase add/finalize is important: objects get indices before being publicly discoverable. Cleanup has sleepable vs atomic behavior for AHs. Timeouts during teardown are warned but not fatal, so leak-like states can degrade cleanup semantics.
