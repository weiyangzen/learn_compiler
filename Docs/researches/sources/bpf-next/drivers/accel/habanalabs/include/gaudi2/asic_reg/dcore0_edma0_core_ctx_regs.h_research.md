# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_ctx_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_ctx_regs.h`
Register address map for `DCORE0_EDMA0_CORE_CTX` (`DMA_CORE_CTX`). It matches the KDMA context layout exactly: indexing, geometry, base/offset addresses, completion writeback, and commit. Dependency is on the shared DMA core context bitfield model, visible earlier in `arc_farm_kdma_ctx_masks.h` but not repeated here. Integration role is programming a single EDMA0 transfer context. Study note: the one-to-one structural correspondence with KDMA strongly suggests reused DMA context IP across farm and dcore blocks.
