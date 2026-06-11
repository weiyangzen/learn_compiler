# Research: sources/bpf-next/drivers/infiniband/core/umem_odp.c

Source group: `group-001969-ae5f745e3ce9`
Grouped report: `Docs/researches/groups/group-001969-ae5f745e3ce9_research.md`

## `sources/bpf-next/drivers/infiniband/core/umem_odp.c`
Purpose: on-demand-paging `ib_umem` support. It records an MM range plus notifier state instead of pinning upfront, then faults/maps pages lazily and tears them down on invalidation.

Important symbols/configuration:
- `ib_init_umem_implicit_odp()` and `ib_umem_odp_alloc_implicit()`: parent ODP object with no VA range, used to anchor children to an MM/TGID.
- `ib_init_umem_odp()`: computes aligned VA range, allocates PFN/DMA map storage, and inserts an `mmu_interval_notifier`.
- `ib_umem_odp_alloc_child()` and `ib_umem_odp_get()`: child or standalone ODP umem constructors.
- `ib_umem_odp_map_dma_and_lock()`: faults HMM PFNs, retries against interval invalidations, then returns with `umem_mutex` held so the caller can safely update device page tables.
- `ib_umem_odp_unmap_dma_pages()`: unmaps and clears mapped PFNs, dirtying writable pages when needed.
- `ib_umem_odp_release()`: frees notifier/map state and the PID reference.

Dependencies:
- HMM/MMU interval notifier APIs: `hmm_range_fault`, `mmu_interval_read_begin/retry`, `hmm_dma_map_alloc/free`.
- RDMA ODP helpers/macros from `rdma/ib_umem_odp.h`.

Integration role:
- Supplies lazy page fault plumbing for ODP-capable devices and transports.
- Couples userspace VA lifetime to driver-managed device page tables through notifier invalidations and explicit map/unmap calls.

Risks:
- The visible `ib_umem_odp_map_dma_and_lock()` stops after validating HMM PFN state; device-specific DMA mapping/page-table population clearly continues elsewhere, so lock handoff semantics are easy to misuse.
- MM lifetime is delicate: implicit parent uses `mmgrab`, child/normal ODP constructors temporarily require `mmget_not_zero()` for notifier insertion.
- Hugepage/page-shift mismatches are rejected late during fault processing.

Study notes:
- Track three layers separately: object lifetime (`tgid`, `owning_mm`), notifier coverage (`start/end`), and current mapped PFNs (`map.pfn_list`, `npages`).
- Retry logic around `mmu_interval_read_retry()` is central to correctness under concurrent invalidation.
