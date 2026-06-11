# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace_mmu.h

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_mmu.h`
- Purpose: MMU notifier / RB-tree lifetime tracing.
- Important events: `hfi1_mmu_rb_insert`, `hfi1_mmu_rb_search`, `hfi1_mmu_mem_invalidate`, `hfi1_mmu_rb_evict`, `hfi1_mmu_release_node`.
- Dependencies/integration: logs `struct mmu_rb_node` address/length/refcount and search ranges. Useful where user-memory registration and invalidation interact with RDMA mappings.
- Risks/study notes: no direct TID RDMA logic here, but it is relevant background when studying page lifetime and invalidation around DMA-backed RDMA buffers.
