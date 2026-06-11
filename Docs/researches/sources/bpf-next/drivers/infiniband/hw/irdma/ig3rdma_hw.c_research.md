# Research: sources/bpf-next/drivers/infiniband/hw/irdma/ig3rdma_hw.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/ig3rdma_hw.c`
- Purpose: generation-3+ hardware setup for interrupt ops, capability flags, stat map installation, and MMIO region address resolution across multiple mapped regions.
- Important symbols: `ig3rdma_irq_ops` only provides generic enable/disable hooks; `ig3rdma_hw_stat_map[]` defines gen3 stats indices; `ig3rdma_init_hw()` fills feature flags such as `IRDMA_FEATURE_64_BYTE_CQE`, `IRDMA_FEATURE_SRQ`, and page-size/device-page limits; `ig3rdma_get_reg_addr()` resolves register offsets to actual mapped regions.
- Dependencies: depends on `ig3rdma_hw.h`, `protos.h`, and generic `irdma` types.
- Integration role: abstracts newer IDPF-style hardware where MMIO space is split into a core RDMA region plus auxiliary mapped regions, unlike simple base+offset generations.
- Risks/study notes: IRQ register spacing differs for PF vs VF (`0x400` stride vs dense indexing), so callers must pass the correct `is_pf`. `ig3rdma_get_reg_addr()` warns once if a register offset misses all regions, making bad region metadata a likely hard failure.
