# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_odp.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_odp.c`
- Purpose: On-demand paging support for RXE memory regions, including page faulting, notifier invalidation, ODP copy helpers, atomics, flush, and `advise_mr` prefetch.
- Important symbols: `rxe_mn_ops` wires `mmu_interval_notifier`; `rxe_odp_map_range_and_lock()` ensures pages are present and locks `umem_mutex`; `rxe_odp_mr_copy()` is the common mapped-copy path; `rxe_odp_atomic_op()` and `rxe_odp_do_atomic_write()` implement ODP-backed atomics; `rxe_ib_advise_mr()` exposes prefetch advice modes.
- Dependencies/config: Requires HMM/MMU notifier APIs and RDMA ODP core (`ib_umem_odp_*`). Feature availability is gated by `CONFIG_INFINIBAND_ON_DEMAND_PAGING`; PMEM flush uses `arch_wb_cache_pmem()`.
- Integration role: Extends the MR subsystem used by responder/requester data movement so normal copy/atomic/flush logic can operate on demand-paged user memory.
- Risks/study notes: Locking is central: several helpers return with `umem_mutex` held and require explicit unlock by callers. Page alignment and PFN validity checks are manual. Atomic operations rely on global `atomic_ops_lock` and page-local mapping discipline.
