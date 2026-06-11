# Research: sources/bpf-next/include/rdma/ib_umem.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_umem.h`
Purpose: user-memory registration abstraction for RDMA, including regular pinned memory and dma-buf backed memory. Important symbols: `struct ib_umem`, `struct ib_umem_dmabuf`, inline geometry helpers (`ib_umem_offset()`, `ib_umem_start_dma_addr()`, `ib_umem_num_dma_blocks/pages()`), and config-gated APIs for get/release/copy/page-size selection plus dma-buf pin/map/revoke flows. Dependencies/integration: couples `ib_device` with `mm_struct`, scatter-gather tables, DMA mappings, and dma-buf attachments; this is core to user MR registration. Risks are lifetime and revocation complexity, address alignment/page-size math correctness, and feature stubbing under `CONFIG_INFINIBAND_USER_MEM`; study note: the inline page/block calculations are central for understanding MR sizing and HW page compatibility.
