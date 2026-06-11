# Research: sources/bpf-next/drivers/infiniband/core/umem.c

Source group: `group-001969-ae5f745e3ce9`
Grouped report: `Docs/researches/groups/group-001969-ae5f745e3ce9_research.md`

## `sources/bpf-next/drivers/infiniband/core/umem.c`
Purpose: pinning and DMA-mapping ordinary userspace memory for RDMA MRs, plus helper logic for page-size selection and copying back out of an `ib_umem`.

Important symbols/configuration:
- `__ib_umem_release()`: unmaps DMA, unpins pages, optionally dirties writable pages, and frees the append SG table.
- `ib_umem_find_best_pgsz()`: chooses the largest compatible hardware page size from a bitmap by analyzing VA/PA alignment and SG discontinuities.
- `ib_umem_get()`: validates address/size, enforces `RLIMIT_MEMLOCK`, pins pages with `pin_user_pages_fast()`, builds SG append tables, and DMA maps them.
- `ib_umem_release()`: dispatches release for plain, dma-buf, or ODP umems.
- `ib_umem_copy_from()`: SG-buffer copy helper with bounds checking.

Dependencies:
- MM/GUP APIs, DMA mapping APIs, SG append-table helpers.
- `ib_umem_num_pages()`, `ib_access_writable()`, `ib_dma_*`, and ODP/dmabuf helpers from RDMA core.

Integration role:
- Base implementation behind user MR registration for non-ODP, non-dmabuf memory.
- Supplies SG/DMA layout and chosen IOVA/page-size constraints to device drivers.

Risks:
- Memlock accounting is critical: pinned pages are charged before pinning completes and must be unwound exactly on every failure path.
- Long-term GUP (`FOLL_LONGTERM`) and DMA mapping semantics are sensitive for filesystem/COW/hugepage interactions.
- `ib_umem_find_best_pgsz()` affects HW page table format; subtle alignment mistakes can create invalid MR mappings.

Study notes:
- Read `ib_umem_get()` with `__ib_umem_release()` to understand the unwind model.
- `ib_umem_find_best_pgsz()` is one of the more algorithmic routines in this set; its mask accumulation explains how mixed SG contiguity constrains page size.
