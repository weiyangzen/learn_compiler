# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma.h

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma.h`
This is the central internal header for ERDMA state and helpers. Important symbols are the queue/control structs (`erdma_eq`, `erdma_cmdq_sq/cq`, `erdma_cmdq`), resource bookkeeping (`erdma_resource_cb`), device attributes (`erdma_devattr`), the top-level `struct erdma_dev`, and inline helpers like `get_queue_entry()` plus MMIO read/write wrappers. It depends on `erdma_hw.h`, RDMA core, PCI/net/xarray infrastructure, and its main study value is understanding ownership: which sub-struct is initialized by which source file and which locks/refcounts protect it.
