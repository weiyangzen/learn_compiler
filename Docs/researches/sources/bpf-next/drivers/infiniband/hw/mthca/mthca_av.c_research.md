# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_av.c

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_av.c`
- Purpose: address-handle creation, destruction, serialization, and static-rate conversion for mthca UD traffic.
- Important symbols: `struct mthca_av`, `mthca_rate_to_ib()`, `mthca_get_rate()`, `mthca_create_ah()`, `mthca_destroy_ah()`, `mthca_read_ah()`, `mthca_ah_query()`, AV table init/cleanup.
- Dependencies: RDMA AH helpers (`rdma_ah_*`), `mthca_alloc`, DMA pool APIs, optional on-HCA DDR AV storage via BAR4 mapping.
- Integration role: translates RDMA AH attributes into the hardware AV format and chooses where AV storage lives: kmalloc, PCI DMA pool, or on-HCA memory.
- Risks: behavior differs sharply between MemFree and non-MemFree devices; `MTHCA_AH_ON_HCA` AHs cannot be fully queried/read back; old firmware rate semantics are special-cased.
- Study notes: non-GRH AVs still force `dgid[3] = 2` as an Arbel workaround; AV allocation falls back progressively from on-HCA storage to host memory.
