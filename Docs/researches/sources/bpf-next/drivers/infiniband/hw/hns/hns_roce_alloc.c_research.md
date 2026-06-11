# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_alloc.c

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_alloc.c`
Purpose: generic buffer and bitmap cleanup helpers for the HNS RoCE driver.

Important symbols: `hns_roce_buf_alloc()` allocates coherent DMA “trunks” sized from requested buffer size, page shift, and flags (`DIRECT`, `NOSLEEP`, `NOFAIL`). `hns_roce_buf_free()` frees trunks. `hns_roce_get_kmem_bufs()` and `hns_roce_get_umem_bufs()` export DMA page addresses from kernel or user-backed memory. `hns_roce_cleanup_bitmap()` tears down ID allocators/xarrays for XRC, SRQ, QP, CQ, MR, PD, UAR.

Dependencies: coherent DMA APIs, RDMA block iterators, and many table/IDA objects declared in `hns_roce_device.h`.

Integration role: shared allocation substrate used by MTR/HEM/resource code.

Risks/study notes: `NOFAIL` here does not mean full-size success; it only guarantees failure if zero trunk allocation succeeded. Callers must tolerate undersized buffers via `buf->npages`. `page_shift < HNS_HW_PAGE_SHIFT` is rejected early.
